# Chapter 6: Acceptance Testing Framework

In our last chapter, [Tekton Integration](05_tekton_integration_.md), we put our `ec` tool on an automated assembly line, creating a quality-control gate that checks every piece of software we build. Our setup is powerful and automated. But this raises a crucial question: how do we know our quality-control gate itself is working correctly?

How can we test that our policies correctly catch bad images but allow good ones? How can we test complex scenarios, like a signature service being temporarily unavailable, without a complicated, real-world setup?

For this, we need a **flight simulator** for our CLI. We need a safe, controlled, and repeatable environment where we can simulate any condition and verify that `ec` behaves exactly as expected. This is the job of the **Acceptance Testing Framework**.

### What is an Acceptance Test?

An acceptance test answers the question: "Does the system, as a whole, meet the user's requirements?" Instead of testing small, individual functions inside the code, it tests the final, compiled `ec` program from the outside, just like a user would.

The `cli` project's acceptance testing framework is a comprehensive system designed to:
*   **Write tests in plain English:** Using a format called Gherkin, test scenarios are readable by developers, QA, and even product managers.
*   **Simulate the entire world:** It automatically starts up temporary, fake versions of external systems like a Kubernetes API, a container registry, and a signature service.
*   **Run the real `ec` binary:** It executes the actual `ec` command-line tool against this simulated world.
*   **Verify the outcome:** It checks the command's exit code, standard output, and standard error to ensure they are exactly what we expect.

This "flight simulator" allows us to test the most complex interactions of our CLI in a fully isolated and predictable way.

### How a Test is Written: The Gherkin Language

Tests are written in `.feature` files using a language called Gherkin. It's designed to be non-technical and descriptive. The project uses a Go version of this testing framework called **Godog**.

Let's look at a simplified test scenario from `features/validate_image.feature`:

```gherkin
# From: features/validate_image.feature

Scenario: happy day
  Given a key pair named "known"
  And an image named "acceptance/ec-happy-day"
  And a valid image signature of "acceptance/ec-happy-day" image signed by the "known" key
  When ec command is run with "validate image --image ${REGISTRY}/acceptance/ec-happy-day --policy ... --public-key ${known_PUBLIC_KEY}"
  Then the exit status should be 0
  And the output should match the snapshot
```

This reads almost like a story. It follows a simple structure:
*   **Given:** Describes the setup. What does the world look like before we start? Here, we're saying we need a key pair and a signed image.
*   **When:** Describes the action. What do we do? We run the `ec validate image` command.
*   **Then:** Describes the expected result. What should happen after the action? We expect the command to succeed (exit status 0) and the output to be correct.

These plain English steps are not magic. Each line is linked to a small piece of Go code called a "step definition" that performs the actual work.

### Under the Hood: A Flight Simulator Built from Code

When you run the acceptance tests, a whole simulated world springs to life. This is orchestrated by several tools and a lot of clever Go code in the `acceptance/` directory.

```mermaid
sequenceDiagram
    participant TestRunner as `go test`
    participant Godog as Godog Framework
    participant StepDefinitions as Step Definition (Go Code)
    participant Testcontainers
    participant Stubs as (Registry, K8s API Stubs)
    participant ecCLI as ec CLI (Subprocess)

    TestRunner->>Godog: Run "happy day" scenario
    Godog->>StepDefinitions: Execute `Given a stub registry running`
    StepDefinitions->>Testcontainers: Start container for a registry
    Testcontainers-->>Stubs: Registry is running
    Godog->>StepDefinitions: Execute `When ec command is run ...`
    StepDefinitions->>ecCLI: exec.Command("ec", "validate", ...)
    ecCLI->>Stubs: `ec` talks to fake registry & API
    Stubs-->>ecCLI: Return fake data
    ecCLI-->>StepDefinitions: Command finishes (exit 0)
    Godog->>StepDefinitions: Execute `Then the exit status should be 0`
    StepDefinitions->>StepDefinitions: Assert exit code == 0 (Success!)
```

Let's look at the key components of this simulator.

#### 1. Testcontainers: Building the World

To simulate external services, the framework uses **Testcontainers**. This amazing library lets you programmatically start and stop Docker containers for your tests.

In our "happy day" scenario, the step `Given a stub registry running` triggers Go code that uses Testcontainers to launch a real, temporary container registry.

```go
// Simplified from: acceptance/registry/registry.go

// startStubRegistry creates and starts the stub image registry
func startStubRegistry(ctx context.Context) (context.Context, error) {
	// Define a container request for a registry image
	req := testcontainers.ContainerRequest{
		Image:        "docker.io/registry:2.8.1",
		ExposedPorts: []string{"5000/tcp"},
		WaitingFor:   wait.ForHTTP("/v2/"), // Wait until the registry is ready
	}

	// Ask Testcontainers to start the container
	registry, err := testcontainers.GenericContainer(ctx, ...)
	// ...

	// Get the random port it's running on and save it for the test
	port, _ := registry.MappedPort(ctx, "5000/tcp")
	state.HostAndPort = fmt.Sprintf("localhost:%d", port.Int())
	return ctx, nil
}
```
This code starts a Docker container with a container registry inside it, waits for it to be ready, and then stores its address (like `localhost:54321`) to be used by the `ec` command later in the test.

#### 2. Wiremock: Faking the APIs

For HTTP-based services like the Kubernetes API or the Rekor signature log, we use a tool called **Wiremock**. It's an HTTP server that can be programmed to return specific responses for specific requests. We run Wiremock inside a Testcontainer.

The step `Given policy configuration named "ec-policy" with specification ...` triggers code that tells Wiremock: "If you get a request for a Kubernetes `EnterpriseContractPolicy` named `ec-policy`, return this exact JSON response."

```go
// Simplified from: acceptance/kubernetes/stub/stub.go

// CreateNamedPolicy stubs a response from the fake apiserver.
func (s stubCluster) CreateNamedPolicy(ctx context.Context, name string, spec string) error {
	// The URL that `ec` will try to access
	url := fmt.Sprintf("/apis/appstudio.redhat.com/v1alpha1/.../enterprisecontractpolicies/%s", name)

	// The fake JSON body to return
	responseBody := fmt.Sprintf(`{ "spec": %s }`, spec)

	// Tell Wiremock to stub this request
	return wiremock.StubFor(ctx,
		wiremock.Get(wiremock.URLPathEqualTo(url)).
			WillReturnResponse(
				wiremock.NewResponse().WithBody(responseBody).WithStatus(200),
			),
	)
}
```
Now, when `ec` tries to fetch the policy from Kubernetes, it talks to our fake Wiremock server, which gives it the exact data our test needs.

#### 3. The Action: Running the `ec` Command

The `When` step is where we finally run the real `ec` tool. The Go step definition uses Go's built-in `os/exec` package to run our compiled binary as a separate process, capturing its output.

```go
// Simplified from: acceptance/cli/cli.go

// ecCommandIsRunWith launches the ec command line.
func ecCommandIsRunWith(ctx context.Context, parameters string) (context.Context, error) {
	// The path to our compiled binary
	ec_binary := "dist/ec_linux_amd64"

	// Substitute variables like ${REGISTRY} with the real address of our test container
	args := os.Expand(parameters, func(key string) string {
		return getVariableFromTestContext(key) // e.g., returns "localhost:54321"
	})

	// Create the command to run
	cmd := exec.Command(ec_binary, strings.Split(args, " ")...)

	// Capture stdout and stderr
	var stdout, stderr bytes.Buffer
	cmd.Stdout = &stdout
	cmd.Stderr = &stderr

	// Run the command!
	cmd.Run()

	// Store the results (stdout, stderr, exit code) in the context for the 'Then' steps
	return context.WithValue(ctx, processStatusKey, ...), nil
}
```

#### 4. The Verdict: Checking the Results

The `Then` steps are simple functions that retrieve the command's results from the test context and compare them against what the Gherkin test specified.

```go
// Simplified from: acceptance/cli/cli.go

// theExitStatusIs checks the exit status of the command.
func theExitStatusIs(ctx context.Context, expected int) error {
	// Get the results from the context
	status := getStatusFromContext(ctx)

	// Compare the actual exit code with the expected one
	if status.Cmd.ProcessState.ExitCode() != expected {
		return fmt.Errorf("ec exited with %d but expected %d", ...)
	}

	return nil
}
```
If the assertion fails, Godog marks the test as failed and prints a detailed report, including the command that was run and its full output, making it easy to debug.

### Conclusion: Trusting Our Tools

You've now seen the "flight simulator" that gives us confidence in the `ec` tool.

*   The **Acceptance Testing Framework** validates the entire `ec` application from a user's perspective.
*   Tests are written in a readable, plain-English format called **Gherkin**, using `Given`, `When`, and `Then`.
*   Behind the scenes, **Testcontainers** and **Wiremock** create a simulated world with fake registries and APIs.
*   Go **step definitions** connect the English steps to the code that sets up the simulation, runs the real `ec` binary, and asserts the results.

This powerful framework ensures that `ec` is reliable, predictable, and ready for its critical role as the automated quality gate in our software supply chain.

---

**A Final Word**

Congratulations! You have completed the tour of the `conforma/cli` project. Throughout these chapters, you've journeyed from the highest-level concepts to the nitty-gritty implementation details.

You've learned about:
*   The **[Application Snapshot](01_application_snapshot_.md)**, the "what" of our validation.
*   The **[Policy Configuration](02_policy_configuration_.md)**, the "rules" of our validation.
*   The **[CLI Commands](03_cli_commands_.md)**, the user's control panel.
*   The **[Policy Evaluation Engine](04_policy_evaluation_engine_.md)**, the OPA-powered heart of the system.
*   The **[Tekton Integration](05_tekton_integration_.md)**, which puts `ec` on the automated assembly line.
*   And finally, the **Acceptance Testing Framework**, the flight simulator that ensures it all works.

You now have a deep understanding of how this powerful tool is architected and how each piece contributes to securing the software supply chain. We hope this journey has been enlightening and empowers you to use, extend, and contribute to the project with confidence. Happy coding

---

Generated by [AI Codebase Knowledge Builder](https://github.com/The-Pocket/Tutorial-Codebase-Knowledge)
