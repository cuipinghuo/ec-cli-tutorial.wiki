# Chapter 6: Acceptance Testing Framework

In the [previous chapter](05_rego_built_in_functions_.md), you learned how to supercharge your policies with **[Rego Built-in Functions](05_rego_built_in_functions_.md)**, allowing them to perform complex checks like inspecting files inside a container image.

You now know how to write, run, and empower policies. But how do we, the developers of `ec-cli`, ensure that the tool itself works reliably? `ec-cli` depends on a whole constellation of external services: Kubernetes, a container registry, a Rekor transparency log, and a Git server. Testing it against real, live services would be slow, expensive, and difficult to reproduce.

This is the problem the **Acceptance Testing Framework** solves.

## What's the Big Idea?

Imagine you're building a new car engine. To test it, you wouldn't immediately install it in a car and drive it on a busy highway. That would be risky and inefficient. Instead, you'd mount it on a special test stand called a dynamometer. This stand can safely *simulate* all the conditions of a real drive—load, speed, temperature—in a perfectly controlled and repeatable way.

The Acceptance Testing Framework is `ec-cli`'s dynamometer.

It's a self-contained test environment that programmatically creates temporary, fake versions of everything `ec-cli` needs to talk to. For every test run, it spins up a miniature universe with its own Kubernetes cluster, container registry, and more. It then runs the actual, compiled `ec-cli` binary against this controlled environment to verify its behavior from end to end.

This ensures that every feature, from the simplest command to the most complex policy evaluation, works exactly as expected in a realistic, integrated setting.

## How the Tests are Written: Gherkin

The tests themselves aren't written in a complex programming language. They are written in a simple, human-readable format called **Gherkin**. Gherkin files use plain English to describe how the software should behave, making the tests accessible to everyone, not just developers.

A Gherkin test follows a simple `Given-When-Then` structure:
*   **Given**: Sets up the world. This is the initial state of our test universe.
*   **When**: Describes the action. This is where we run an `ec-cli` command.
*   **Then**: Asserts the result. This is where we check if the outcome was what we expected.

Let's look at a simplified test scenario from `features/validate_image.feature`:

```gherkin
Scenario: happy day
  Given a key pair named "known"
  And an image named "acceptance/ec-happy-day"
  And a valid image signature of "acceptance/ec-happy-day" image signed by the "known" key
  And a valid Rekor entry for image signature of "acceptance/ec-happy-day"

  When ec command is run with "validate image --image ${REGISTRY}/acceptance/ec-happy-day ..."

  Then the exit status should be 0
  And the output should match the snapshot
```

Even without knowing the code, you can understand exactly what this test is doing:
1.  **Given** that we have a key, an image, and a valid signature...
2.  **When** we run `ec validate image` on it...
3.  **Then** the command should succeed (exit status 0) and the output should be correct.

## Under the Hood: The Go Test Harness

While the tests are written in English, there's powerful Go code working behind the scenes. The project uses a tool called **Godog**, which connects each line of Gherkin to a specific Go function called a "step definition."

When a test runs, Godog reads the Gherkin file line by line and executes the corresponding Go function. This Go code is what actually builds our temporary test universe.

Here's a high-level view of the process:

```mermaid
sequenceDiagram
    participant User
    participant Godog as "Test Runner (Godog)"
    participant StepDefs as "Step Definitions (Go Code)"
    participant Testcontainers
    participant FakeServices as "Fake Services (in Docker)"
    participant ec_cli as "ec-cli Binary"

    User->>Godog: Runs `make acceptance`
    Godog->>StepDefs: Reads "Given a stub registry running"
    StepDefs->>Testcontainers: Asks to create a registry container
    Testcontainers->>FakeServices: Starts registry container
    Godog->>StepDefs: Reads "When ec command is run with..."
    StepDefs->>ec_cli: Executes `ec validate image ...` with fake registry URL
    ec_cli->>FakeServices: `ec-cli` connects to the fake registry
    ec_cli-->>StepDefs: Command finishes, returns output
    Godog->>StepDefs: Reads "Then the exit status should be 0"
    StepDefs->>StepDefs: Asserts exit code is 0
```

This elegant system combines human-readable test cases with a powerful, automated Go framework.

### Creating the Fake Universe

The magic of creating the temporary services happens using a library called **Testcontainers**. With just a few lines of code, we can ask it to start any service we need inside a Docker container.

Let's look at a simplified snippet from `acceptance/registry/registry.go` that starts our fake container registry.

```go
// From: acceptance/registry/registry.go

func startStubRegistry(ctx context.Context) (context.Context, error) {
    // Define what we want to run.
    req := testcontainers.ContainerRequest{
        Image: "docker.io/registry:2.8.1",
        ExposedPorts: []string{"5000/tcp"},
        WaitingFor:   wait.ForHTTP("/v2/"), // Wait until the registry is ready
    }

    // Ask Testcontainers to start the container.
    registry, err := testcontainers.GenericContainer(ctx, testcontainers.GenericContainerRequest{
        ContainerRequest: req,
        Started:          true,
    })
    // ... then we get its temporary address and save it for the test.
}
```
This function tells Testcontainers to download the official registry image and run it. The framework automatically finds an available port on your machine and connects the container to it, giving our test a fully functional, private registry. The same pattern is used to start a fake Kubernetes cluster and Git server.

### Faking APIs with WireMock

For some services like the Rekor transparency log, we don't even need to run the real software. We just need a fake HTTP server that *pretends* to be Rekor. For this, the framework uses a tool called **WireMock**.

The `Given stub rekord running` step starts WireMock and programs it to respond to specific API calls.

```go
// From: acceptance/rekor/rekor.go

func stubRekordRunning(ctx context.Context) (context.Context, error) {
    // ... start WireMock ...

    // Tell WireMock: "If you get a GET request for this path..."
    err = wiremock.StubFor(ctx, wiremock.Get(wiremock.URLPathEqualTo("/api/v1/log/publicKey")).
        // "...then return this specific public key with a 200 OK status."
        WillReturnResponse(
            wiremock.NewResponse().WithBody(string(state.KeyPair.PublicBytes)),
        ))
    
    // ... other stubs are created for other Rekor API calls
    return ctx, nil
}
```
This is an incredibly powerful way to test interactions with any HTTP API without depending on the real service being available.

### Running the `ec-cli` Command

Finally, the `When ec command is run with...` step executes the compiled `ec-cli` binary, passing in the URLs of all our fake services as environment variables or command-line flags.

```go
// From: acceptance/cli/cli.go

func ecCommandIsRunWith(ctx context.Context, parameters string) (context.Context, error) {
    // Find the compiled 'ec' binary.
    ec := path.Join("dist", "ec_...")

    // Get the environment with fake service URLs created by previous steps.
    ctx, environment, vars, err := variables(ctx)

    // Substitute variables like ${REGISTRY} in the Gherkin command string.
    args := os.Expand(parameters, func(key string) string { return vars[key] })

    // Prepare and run the actual command.
    cmd := exec.Command(ec, strings.Split(args, " ")...)
    cmd.Env = environment // Pass in fake service URLs
    
    // Capture stdout, stderr, and the exit code to be checked in the "Then" step.
    err = cmd.Run()
    // ...
}
```
This step ties everything together. It runs the real `ec-cli` code against our perfectly controlled, completely fake universe, allowing the `Then` steps to precisely verify its behavior.

## Conclusion

You've just taken a look behind the curtain at how `ec-cli` is built and tested for reliability.

*   The **Acceptance Testing Framework** creates a reliable, **self-contained environment** for end-to-end testing.
*   Tests are written in human-readable **Gherkin** (`Given-When-Then`), making them easy to understand.
*   A Go test harness uses tools like **Testcontainers** and **WireMock** to automatically create fake versions of all external services (Kubernetes, Registry, Rekor, Git).
*   This process ensures that `ec-cli` works correctly in a complex, integrated setting without requiring any slow or error-prone manual setup.

Congratulations! You've journeyed through the core concepts of `ec-cli`, from understanding the **[Application Snapshot](01_application_snapshot_.md)** and **[Policy Configuration](02_policy_configuration_.md)**, to automating checks with **[Tekton Tasks](04_tekton_tasks_.md)**, and even seeing how the tool itself is tested. You are now well-equipped to use, configure, and contribute to `ec-cli` to secure your software supply chain.

---

Generated by [AI Codebase Knowledge Builder](https://github.com/The-Pocket/Tutorial-Codebase-Knowledge)