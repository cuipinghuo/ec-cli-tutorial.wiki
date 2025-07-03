# Chapter 2: Policy Configuration

In the [previous chapter](01_application_snapshot_.md), we learned how to tell `ec-cli` *what* to check using an **[Application Snapshot](01_application_snapshot_.md)**. It's like handing a security guard a list of doors to inspect.

But how does the guard know what "inspected" means? Do they just check if the door is closed? Or do they need to check if it's locked, if the alarm is set, and if the key used was an authorized one?

This is where the **Policy Configuration** comes in. It’s the master rulebook that tells `ec-cli` *how* to perform its validation. It's the "how to check it" that complements our "what to check."

## What's the Big Idea?

Think of the Policy Configuration as the high-level set of instructions for `ec-cli`. It doesn't contain the nitty-gritty rules themselves (those are written in a language called Rego). Instead, it orchestrates the entire process by answering a few key questions:

1.  **Where are the rules?** It points to the location of your detailed policy files, which could be in a Git repository or an OCI registry (like where you store container images).
2.  **Who is a trusted signer?** It specifies the public key or keyless identity that must have been used to sign the software and its attestations.
3.  **Which rules should I apply?** It can be configured to include or exclude specific rules, giving you fine-grained control over the validation.

It's the "contract" that your software must adhere to.

## What Does a Policy Configuration Look Like?

A Policy Configuration is a YAML file that defines the validation criteria. Let's look at a simple example.

Imagine a file named `my-company-policy.yaml`:

```yaml
# A short description of this policy.
description: "Standard policy for all our production services."

# The public key used to verify signatures.
publicKey: "k8s://my-team-namespace/my-public-key"

# Where to find the detailed rule definitions.
sources:
  - name: "Default Release Policies"
    policy:
      - "oci::quay.io/enterprise-contract/ec-release-policy:latest"
```

Let's break this down:

*   `description`: Just a human-readable note about what this policy is for.
*   `publicKey`: This is crucial for security. It tells `ec-cli` which public key to use to verify that your container images and their attestations have been signed by a trusted source. Here, it's pointing to a key stored in a Kubernetes cluster.
*   `sources`: This is a list of locations where the actual policy rules are stored.
    *   `policy`: An array of URLs pointing to the rules. In this case, it's pointing to a set of policies stored as an OCI artifact in the `quay.io` registry. The `oci::` prefix tells `ec-cli` how to fetch it.

This file gives `ec-cli` everything it needs to start a validation run.

## How to Provide a Policy to `ec-cli`

You tell `ec-cli` which policy to use with the `--policy` flag (or its shorter version, `-p`). You have several flexible ways to do this.

### 1. The Common Case: A Policy File

You can point directly to a local YAML file.

```bash
ec validate image --image ... --policy my-company-policy.yaml
```

### 2. For Centralized Policies: A Git URL

Many teams store their policies in a Git repository so everyone uses the same rules. `ec-cli` can fetch policies directly from Git.

```bash
# Fetches policy.yaml from the 'default' directory in the repo
ec validate image --image ... --policy github.com/my-org/policies//default?ref=main
```

### 3. For Automation: Inline JSON

Just like with Application Snapshots, you can pass the policy directly as a JSON string. This is very useful in CI/CD scripts.

```bash
ec validate image --image ... --policy '{"publicKey": "...", "sources": [{"policy": ["..."]}]}'
```

This flexibility makes it easy to manage and apply your policies, whether you're working locally or in a fully automated pipeline.

## Under the Hood: How `ec-cli` Loads Your Policy

When you run a command with the `--policy` flag, `ec-cli` needs to figure out what you're pointing to. Is it a file? A Git repo? A Kubernetes resource? Or just a string of JSON?

Here’s a simplified view of what happens when you run `ec validate image --policy my-policy.yaml`:

```mermaid
sequenceDiagram
    participant User
    participant CLI
    participant GetPolicyConfig as GetPolicyConfig()
    participant Filesystem

    User->>CLI: Runs `ec validate ... --policy my-policy.yaml`
    CLI->>GetPolicyConfig: Processes flags and asks to load policy
    GetPolicyConfig->>Filesystem: Tries to read "my-policy.yaml" as a file
    Filesystem-->>GetPolicyConfig: Returns file content
    GetPolicyConfig-->>CLI: Parses YAML and returns a structured Policy object
    CLI->>User: Begins validation using the loaded policy...
```

The logic for handling this is in a function called `GetPolicyConfig`, which in turn relies on the `NewPolicy` constructor. Let's look at a simplified version of the code in `internal/policy/policy.go` that decides how to load the policy reference.

```go
// From: internal/policy/policy.go

func (p *policy) loadPolicy(ctx context.Context, policyRef string) error {
	// ...

	// Does the reference look like JSON or YAML?
	if strings.Contains(policyRef, ":") {
		// It might be inline JSON/YAML or a git/oci URL.
		// The tool will have already downloaded it and passed the content here.
		log.Debug("Read EnterpriseContractPolicy as YAML")
		// Parse the YAML content into our policy structure.
		if err := yaml.Unmarshal([]byte(policyRef), &p.EnterpriseContractPolicySpec); err != nil {
			// Handle error...
		}
	} else {
		// If not, assume it's a Kubernetes resource name like "my-namespace/my-policy".
		log.Debug("Read EnterpriseContractPolicy as k8s resource")
		k8s, _ := kubernetes.NewClient(ctx) // simplified for clarity
		ecp, err := k8s.FetchEnterpriseContractPolicy(ctx, policyRef)
		// ...
		p.EnterpriseContractPolicySpec = ecp.Spec
	}
	return nil
}
```

This code snippet shows the core decision-making process:

1.  It first checks if the `policyRef` string looks like a structured document (e.g., contains a `:` which is common in URLs and YAML). If so, it tries to parse it as YAML. This handles inline policies as well as content fetched from Git or OCI registries.
2.  If the string is simpler (e.g., `my-namespace/my-policy`), it assumes it's a reference to a policy stored in a Kubernetes cluster and tries to fetch it using the Kubernetes API.

This smart logic is what makes the `--policy` flag so powerful and versatile.

## Conclusion

You've now learned about the second core concept of `ec-cli`: the **Policy Configuration**.

*   It's the **master rulebook** that tells `ec-cli` *how* to validate your software.
*   It specifies the **`sources`** for detailed Rego rules and the **`publicKey`** for verifying signatures.
*   You provide it using the flexible **`--policy` flag**, which accepts file paths, Git URLs, Kubernetes references, or even inline JSON.

You now understand the two main inputs: the "what to check" ([Application Snapshot](01_application_snapshot_.md)) and the "how to check it" (Policy Configuration). Next, we'll take a closer look at the command-line interface itself to see how all the pieces fit together.

**Next:** [Chapter 3: CLI Command Structure](03_cli_command_structure_.md)

---

Generated by [AI Codebase Knowledge Builder](https://github.com/The-Pocket/Tutorial-Codebase-Knowledge)