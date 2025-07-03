# Chapter 2: Policy Configuration

In the last chapter, [Application Snapshot](01_application_snapshot_.md), we learned how to tell `ec` *what* to validate by providing it with a list of our container images. That's like handing a quality inspector a shipping manifest.

Now, we need to give the inspector their rulebook. What specific safety checks should they perform? Whose official seal of approval should they look for? This is where the **Policy Configuration** comes in.

### What is a Policy Configuration?

A **Policy Configuration** is the master blueprint for our security and compliance checks. It's a single configuration file that answers critical questions for the `ec` tool:

*   **What are the rules?** It points to the actual policy code (written in a language called Rego) that will be used for validation.
*   **Where are the rules stored?** It specifies the location of the policy code, which can be a Git repository or an OCI registry (the same kind of registry you use for container images).
*   **Who is the authority?** It defines the public key used to verify that your software has been properly signed by a trusted source.

Think of it as the inspector's complete assignment: "Here are the three rulebooks you must use, which you can find at this library (Git repo). For any official seals, only accept the one from this specific person (public key)."

Here is what a very basic Policy Configuration looks like in YAML format:

```yaml
# A minimal policy configuration
description: "My organization's official release policy."

# The public key for verifying signatures.
# This one points to a key stored in a Kubernetes secret.
publicKey: "k8s://openshift-pipelines/public-key"

# A list of sources where our policy rules are located.
sources:
  - name: "Release Policies"
    policy:
      # This points to a specific set of rules in an OCI registry.
      - oci::quay.io/enterprise-contract/ec-release-policy:latest
    data:
      # Policies can also have separate data files.
      - github.com/release-engineering/rhtap-ec-policy//data
```

This file tells `ec`:
1.  Use the public key found in the `public-key` secret in the `openshift-pipelines` Kubernetes namespace.
2.  Download and use the policy rules found at `oci::quay.io/enterprise-contract/ec-release-policy:latest`.
3.  Also, download some configuration data from a GitHub repository to use with those rules.

This configuration is the "contract" in Enterprise Contract. It defines exactly what it means for your software to be considered "compliant".

### How to Provide the Policy to `ec`

You provide this "rulebook" to the `ec` tool using the `--policy` flag. The great thing about `ec` is that it's flexible. You can provide this configuration in several convenient ways.

#### 1. The Local File (Recommended for testing)

You can save your policy as a local file, for example, `my-policy.yaml`.

```bash
ec validate image --image ... --policy my-policy.yaml
```

This is simple, explicit, and great for getting started or testing changes to your policy.

#### 2. The Git Repository (Common for teams)

In a team setting, you'll want to store your policy in a central, version-controlled location. You can point `ec` directly to a Git repository.

```bash
# Point to a policy file in a specific subdirectory of a git repo
ec validate image --image ... --policy github.com/conforma/cli//policies/cli

# Note the double-slash `//` which separates the repo URL from the path inside the repo.
```
`ec` will automatically fetch the `policy.yaml` file from that location in the repository. This is powerful because your policy now lives alongside your code and can be updated through pull requests.

#### 3. The Kubernetes Resource (Best for CI/CD)

In an automated CI/CD environment like Kubernetes, your policy can be stored as a cluster resource called an `EnterpriseContractPolicy`. This is the most common production setup.

```bash
# Use the policy named 'my-corp-policy' from the 'security' namespace
ec validate image --image ... --policy security/my-corp-policy
```
This allows cluster administrators to manage compliance policy centrally for all applications being built and deployed.

#### 4. Inline JSON (Quick and Dirty)

For a quick test, you can even provide the policy as a JSON string directly on the command line.

```bash
ec validate image --image ... --policy '{"publicKey":"...", "sources":[...]}'
```
This is useful for simple scripts, but a file or Git repo is better for anything complex.

### Under the Hood: How `ec` Loads the Policy

No matter how you provide the `--policy` string, `ec` performs a series of steps to turn it into a usable configuration object.

1.  **Detect the Source:** `ec` first looks at the string you provided. Is it a file path? A `github.com` URL? A `[namespace]/[name]` reference? Or a JSON blob?
2.  **Fetch the Content:** Based on the source type, it fetches the raw YAML or JSON content. This might mean reading a local file, cloning a Git repo, or talking to the Kubernetes API.
3.  **Parse and Validate:** It parses the content into an internal `Policy` object. It also validates the structure against a predefined schema to make sure required fields like `sources` are present.
4.  **Prepare for Use:** The final, standardized `Policy` object is then passed to the rest of the `ec` tool.

This process ensures that the [Policy Evaluation Engine](04_policy_evaluation_engine.md) doesn't have to care *where* the policy came from; it just gets a consistent, ready-to-use configuration.

```mermaid
sequenceDiagram
    participant User
    participant ec CLI
    participant PolicyLoader as policy package
    participant Source (Git/File/K8s)

    User->>ec CLI: ec validate image --policy <source_ref>
    ec CLI->>PolicyLoader: NewPolicy("<source_ref>")
    PolicyLoader->>PolicyLoader: Detect if source is Git, File, or K8s
    PolicyLoader->>Source: Fetch policy content
    Source-->>PolicyLoader: Return YAML/JSON text
    PolicyLoader->>PolicyLoader: Parse text into internal Policy object
    PolicyLoader-->>ec CLI: Return standardized Policy object
```

The code that handles this logic lives in `internal/policy/policy.go`. The `NewPolicy` function is the main entry point.

```go
// From: internal/policy/policy.go

// NewPolicy constructs and returns a new instance of Policy.
func NewPolicy(ctx context.Context, opts Options) (Policy, error) {
	p := policy{
		// ...
	}

	// This is where the magic happens!
	// It loads from a file, Git, Kubernetes, or inline string.
	if err := p.loadPolicy(ctx, opts.PolicyRef); err != nil {
		return nil, err
	}

	// Overwrite parts of the policy with command-line flags if provided.
	if opts.PublicKey != "" {
		p.PublicKey = opts.PublicKey
	}
	// ...

	return &p, nil
}
```

The `loadPolicy` method within it contains the logic to distinguish between the different sources.

```go
// From: internal/policy/policy.go

func (p *policy) loadPolicy(ctx context.Context, policyRef string) error {
	// A colon usually means it's an inline YAML/JSON object.
	if strings.Contains(policyRef, ":") {
		// ... logic to parse the YAML/JSON string ...
	} else {
		// Otherwise, assume it's a Kubernetes resource reference.
		k8s, _ := kubernetes.NewClient(ctx)
		ecp, err := k8s.FetchEnterpriseContractPolicy(ctx, policyRef)
		// ... handle errors ...
		p.EnterpriseContractPolicySpec = ecp.Spec
	}
	return nil
}
```
*Note: The logic to handle Git URLs and local files happens even before this, in `validate_utils.GetPolicyConfig`, which resolves the URL or file path into its raw text content.*

### Conclusion

You've now learned about the second core concept: the **Policy Configuration**.

*   It's the **"how"** of validation—the master blueprint containing rules, locations, and trusted keys.
*   It's a flexible abstraction that can be provided as a local file, a Git URL, a Kubernetes resource, or even an inline string via the `--policy` flag.
*   `ec` intelligently loads and parses this input into a standard internal object, making the rest of the validation process simple and consistent.

We now know how to specify *what* to validate ([Application Snapshot](01_application_snapshot_.md)) and the *rules* for how to validate it (Policy Configuration). We have all the pieces we need to run a complete check.

Next, we'll see how to put it all together in [Chapter 3: CLI Commands](03_cli_commands_.md).

---

Generated by [AI Codebase Knowledge Builder](https://github.com/The-Pocket/Tutorial-Codebase-Knowledge)
