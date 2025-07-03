# Chapter 5: Rego Built-in Functions

In the [previous chapter](04_tekton_tasks_.md), we learned how to use **[Tekton Tasks](04_tekton_tasks_.md)** to automate our policy checks, turning `ec-cli` into a powerful gatekeeper in our CI/CD pipelines. We know how to run policies, but what can those policies actually *do*?

So far, our policies have only looked at information that was already provided to them, like attestations. But what if a policy needs to know something more? What if it needs to look *inside* the container image itself?

## What's the Big Idea?

Imagine you're a security architect, and you've established a new, critical rule: "No production container image should ever contain a private key file."

How would you enforce this with a policy? The list of files inside a container isn't part of a standard attestation. The policy engine has no way of knowing what's in there. It's like a security guard who can check the shipping label on a sealed box but is forbidden from opening it.

This is the problem that **Rego Built-in Functions** solve.

The Rego language, by design, is "pure." This means a policy can't have side effects—it can't make network requests or access files on the computer running the check. This is a crucial security feature that makes policy evaluation fast, safe, and predictable.

However, `ec-cli` gives your policies special "superpowers" by providing a set of safe, custom functions. These built-in functions act as a secure bridge to the outside world, allowing a policy to ask for more information during its evaluation. They are the guard's special, X-ray scanner that can safely see inside the box without opening it.

## A Policy with Superpowers

Let's write a policy to enforce our rule: "No production container image should ever contain a private key file." We'll assume for this example that any file named `id_rsa` is a private key.

To do this, we'll use a special built-in function provided by `ec-cli`: `ec.oci.image_files`. This function can safely fetch the contents of a file directly from a container image in an OCI registry.

Here's what our Rego policy (`no-private-keys.rego`) might look like:

```rego
# The 'deny' rule will fail the check if its conditions are met.
deny[msg] {
    # 'input.image.url' is the full URL of the image being checked.
    image_ref := input.image.url

    # Call the built-in to check for the existence of the file.
    # It returns an object where keys are file paths.
    files := ec.oci.image_files(image_ref, ["/root/.ssh/id_rsa"])

    # Check if the file was found.
    files["/root/.ssh/id_rsa"]

    # If we get this far, the file exists! Create the failure message.
    msg := "Found a private key file (/root/.ssh/id_rsa) in the image."
}
```

Let's walk through this simple but powerful policy:
1.  `image_ref := input.image.url`: We get the full URL of the container image being validated from the `input` data.
2.  `files := ec.oci.image_files(...)`: This is the magic! We call the built-in function, passing it the image URL and a list of files we're interested in. `ec-cli` handles the job of connecting to the registry and checking for the file.
3.  `files["/root/.ssh/id_rsa"]`: The function returns an object. If our requested file was found, it will be a key in that object. This line checks for its existence.
4.  If the file exists, the `deny` rule is triggered, and `ec-cli` will report a policy failure with our custom message.

This kind of check would be impossible with standard Rego. The built-in function gives our policy the "eyes" it needs to see inside the image.

## Under the Hood: How Built-ins Work

How does `ec-cli` inject these superpowers into the Rego engine? When `ec-cli` starts a validation, it "registers" its custom Go functions with the underlying OPA (Open Policy Agent) library. When the OPA engine evaluates the policy and sees a call to a function like `ec.oci.image_files`, it doesn't execute it directly. Instead, it pauses and calls the corresponding Go function that `ec-cli` registered.

Here's a simplified look at the journey:

```mermaid
sequenceDiagram
    participant Rego Engine (OPA)
    participant ec-cli Go Code
    participant OCI Registry

    Rego Engine (OPA)->>ec-cli Go Code: Sees `ec.oci.image_files(...)`, calls registered Go function
    ec-cli Go Code->>OCI Registry: Connects and requests image layers
    OCI Registry-->>ec-cli Go Code: Sends image layers
    ec-cli Go Code->>ec-cli Go Code: Extracts the requested file (`/root/.ssh/id_rsa`)
    ec-cli Go Code-->>Rego Engine (OPA): Returns file data (or empty if not found)
    Rego Engine (OPA)->>Rego Engine (OPA): Continues policy evaluation with the new data
```

The Go code acts as a safe, trusted intermediary. It handles the messy details of network connections and file extraction, returning only the requested information to the policy. If anything goes wrong (e.g., a network error, or the file doesn't exist), the Go function simply returns an empty result, and the policy continues safely. The policy evaluation never crashes.

Let's look at how a built-in is registered in `internal/rego/oci/oci.go`.

```go
// From: internal/rego/oci/oci.go

func registerOCIImageFiles() {
	decl := rego.Function{
		Name:        "ec.oci.image_files",
		Description: "Fetch structured files (YAML or JSON) from within an image.",
		// ... function signature definition ...
		Memoize:          true, // Cache results for the same input
		Nondeterministic: true, // This function talks to the outside world
	}

	rego.RegisterBuiltin2(&decl, ociImageFiles) // Link the name to the Go function
}
```

This code snippet defines our built-in function for the Rego engine:
*   `Name`: This is the name we use in our Rego policy, `ec.oci.image_files`.
*   `Memoize`: This tells the engine to cache the result. If the policy asks for the same file from the same image again, `ec-cli` won't re-download it.
*   `Nondeterministic`: This flag tells the engine that the function's output might change between runs because it depends on an external system (the OCI registry).
*   `rego.RegisterBuiltin2`: This is the final step that connects the definition to the actual Go function `ociImageFiles` that does the work.

This registration process is how `ec-cli` extends the standard, pure Rego language with powerful, dynamic, and secure data-fetching capabilities.

## Other Powerful Built-ins

`ec-cli` provides a whole suite of built-in functions under the `ec.` namespace. Here are a few more examples:
*   `ec.oci.blob(ref)`: Fetches any raw data blob (like a text file or a binary) from an OCI registry, given its digest.
*   `ec.oci.image_manifest(ref)`: Fetches the entire OCI Image Manifest for an image, allowing you to write policies that check an image's layers or configuration.
*   `ec.purl.is_valid(purl)`: A handy utility to check if a string is a valid Package URL (PURL).
*   `ec.sigstore.verify_image(ref, opts)`: Lets you perform a sigstore signature verification on *another* image from within your policy.

These functions open up a world of possibilities for writing comprehensive security and compliance policies.

## Conclusion

You've just unlocked the superpowers of `ec-cli` policies!

*   Rego is a "pure" language, which is great for security but limits its ability to check external data.
*   `ec-cli` provides **Rego Built-in Functions** (like `ec.oci.image_files`) that act as a secure bridge to the outside world.
*   These functions allow policies to perform powerful, dynamic checks, such as inspecting files inside a container image or fetching its manifest.
*   Under the hood, `ec-cli` registers Go functions with the Rego engine, which handles the complex and potentially risky work of accessing external systems.

You now know how to write, run, and supercharge your policies. But how can you be sure a complex policy you've written actually works as intended? How do you test your own rules?

**Next:** [Chapter 6: Acceptance Testing Framework](06_acceptance_testing_framework_.md)

---

Generated by [AI Codebase Knowledge Builder](https://github.com/The-Pocket/Tutorial-Codebase-Knowledge)