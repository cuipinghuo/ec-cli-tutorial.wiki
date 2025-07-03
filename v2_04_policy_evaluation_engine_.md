# Chapter 4: Policy Evaluation Engine

In the previous chapter, [CLI Commands](03_cli_commands.md), we learned how to use the `ec` control panel. We know how to feed it our ingredients—the [Application Snapshot](01_application_snapshot_.md) and the [Policy Configuration](02_policy_configuration_.md)—and press the "start" button with `ec validate image`.

But what happens inside the machine after we press start? How does it actually decide if our image is "good" or "bad"? Welcome to the engine room!

The **Policy Evaluation Engine** is the heart of the `ec` tool. It's the core logic that executes the policies, defining *how* the check happens.

Think of it as the judge in a courtroom:
*   **The Evidence:** The judge is presented with the [Application Snapshot](01_application_snapshot_.md) and all its associated attestations.
*   **The Law:** The judge consults the rulebook, which is our [Policy Configuration](02_policy_configuration_.md).
*   **The Verdict:** After comparing the evidence against the law, the judge issues a verdict—a set of successes, warnings, or failures.

This engine is the component that performs this critical comparison.

### A Powerful Heart: Open Policy Agent (OPA)

The `ec` tool doesn't reinvent the wheel for its engine. It uses a powerful, industry-standard open-source tool called **Open Policy Agent (OPA)**.

OPA is a general-purpose policy engine. You can give it any structured data (like JSON) and a set of rules, and it will tell you if your data complies with those rules. The rules themselves are written in a special-purpose language called **Rego**.

`ec` acts as a smart conductor. It gathers all the necessary information, prepares it perfectly for OPA, asks OPA to make a decision, and then presents OPA's verdict back to you in a clear, understandable format.

### The Evaluation Process

Let's walk through the three key ingredients the engine needs to do its job.

1.  **The Input (The Evidence)**
    As we saw in Chapter 1, `ec` creates a detailed JSON payload for the image being checked. This file contains the image reference, all its attestations, and the context of the entire application snapshot.

    `input.json`:
    ```json
    {
      "image": { "ref": "quay.io/my-org/api@sha256:123..." },
      "attestations": [
        { "predicateType": "https://slsa.dev/provenance/v0.2", ... }
      ],
      "snapshot": { ... }
    }
    ```

2.  **The Policy Code (The Law)**
    The [Policy Configuration](02_policy_configuration.md) points to one or more sources of policy code. This code is written in Rego. A simple Rego rule might look like this:

    `release.rego`:
    ```rego
    # A simple rule in Rego
    package release

    # The 'deny' rule will be true if the condition inside is met.
    deny[{"msg": "Image is not built from the main branch"}] {
        input.attestations[_].predicate.buildType != "main-branch-build"
    }
    ```
    This tiny piece of code tells OPA: "Add a 'deny' message if any attestation for this image was not built from the main branch."

3.  **The Result (The Verdict)**
    After OPA runs the Rego code against the `input.json`, it produces a list of results. `ec` formats this into a standard structure.

    `results.json`:
    ```json
    {
      "filename": "quay.io/my-org/api@sha256:123...",
      "failures": [
        { "msg": "Image is not built from the main branch" }
      ],
      "successes": [
        { "msg": "Image has a valid SLSA provenance attestation" }
      ]
    }
    ```
    This is the final, structured verdict for our image.

### Under the Hood: The Evaluation Flow

When you run `ec validate image`, the tool orchestrates a clear sequence of events to get from your command to a final result.

```mermaid
sequenceDiagram
    participant CLI as ec validate image
    participant ValidateImage as internal/image/validate.go
    participant Evaluator as Evaluator Interface
    participant OPAEngine as OPA Engine

    CLI->>ValidateImage: Start validation for an image
    ValidateImage->>ValidateImage: Prepare input.json with attestations
    ValidateImage->>Evaluator: Evaluate(input.json, policy)
    Evaluator->>OPAEngine: Run OPA with input.json and Rego policies
    OPAEngine-->>Evaluator: Return raw results (success/deny)
    Evaluator->>Evaluator: Format results into standard `Outcome` struct
    Evaluator-->>ValidateImage: Return formatted `Outcome`
    ValidateImage-->>CLI: Print results to user
```

Let's look at the key pieces of code that make this happen.

#### 1. The Orchestrator: `internal/image/validate.go`

The `ValidateImage` function is the master coordinator. After gathering all the image details and attestations, it creates the `input.json` file. Then, it loops through the available evaluators (in our case, the OPA engine) and asks each one to run the check.

```go
// From: internal/image/validate.go

func ValidateImage(ctx context.Context, ...) (*output.Output, error) {
    // ... logic to fetch attestations and prepare the snapshot ...

	// Create the JSON input file for OPA
	inputPath, _, err := a.WriteInputFile(ctx)
	// ... handle error ...

	var allResults []evaluator.Outcome

	// Loop through each configured evaluator
	for _, e := range evaluators {
		target := evaluator.EvaluationTarget{Inputs: []string{inputPath}}

		// This is the call to the engine!
		results, err := e.Evaluate(ctx, target)
		// ... handle error ...

		allResults = append(allResults, results...)
	}

    // ... format and return the final output ...
}
```
This design is clean and simple. The `ValidateImage` function doesn't need to know *how* evaluation works; it just needs to call the `Evaluate` method.

#### 2. The Contract: `internal/evaluator/evaluator.go`

To make the system flexible, `ec` defines an `Evaluator` interface. An interface in Go is like a contract. It says, "Any component that wants to be an evaluator *must* provide these specific functions."

```go
// From: internal/evaluator/evaluator.go

type Evaluator interface {
	// The main function that runs the check
	Evaluate(ctx context.Context, target EvaluationTarget) ([]Outcome, error)

	// A function to clean up any temporary resources
	Destroy()
}
```
This is powerful because we could, in theory, swap out the OPA engine for a different one, and as long as the new engine respects this `Evaluator` contract, the rest of the `ec` tool would work without any changes.

The interface also defines the standard structure for the "verdict".

```go
// From: internal/evaluator/evaluator.go

// Outcome represents the results from a single policy evaluation.
type Outcome struct {
	Failures   []Result `json:"failures,omitempty"`
	Warnings   []Result `json:"warnings,omitempty"`
	Successes  []Result `json:"successes,omitempty"`
}

// Result is a single finding from a policy.
type Result struct {
	Message  string `json:"msg"`
}
```
This ensures that no matter what engine we use, the final report always looks the same.

#### 3. The OPA Integration: `cmd/opa/opa.go`

`ec` has a clever way of integrating with OPA. Instead of re-implementing OPA's logic, it embeds the OPA tool directly into its own command structure.

```go
// From: cmd/opa/opa.go

import (
	"github.com/open-policy-agent/opa/cmd"
	"github.com/spf13/cobra"
)

var OPACmd *cobra.Command

func init() {
	// This line "borrows" the entire command tree from the OPA project.
	OPACmd = cmd.RootCommand
	OPACmd.Use = "opa" // We rename it to `ec opa`
}
```
This code effectively makes the OPA command line available as `ec opa`, which is useful for debugging policies directly. When the `Evaluator` runs, it programmatically calls this embedded OPA engine with the right set of inputs and policy files.

### Conclusion

You've now explored the engine room of the `ec` tool and understand how it makes decisions.

*   The **Policy Evaluation Engine** is the core logic that executes checks.
*   It's powered by the industry-standard **Open Policy Agent (OPA)** and its policy language, **Rego**.
*   The process is simple: it takes the **Application Snapshot** as JSON input, applies the **Rego policy** code, and produces a structured verdict of failures, warnings, and successes.
*   The code is designed around an `Evaluator` interface, making the system modular and easy to maintain.

So far, we've focused on running `ec` from our local machine. But its real power comes from integrating it into automated systems. How can we run these same checks automatically every time we build new software?

Next, we'll see how `ec` fits into a modern CI/CD pipeline in [Chapter 5: Tekton Integration](05_tekton_integration_.md).

---

Generated by [AI Codebase Knowledge Builder](https://github.com/The-Pocket/Tutorial-Codebase-Knowledge)
