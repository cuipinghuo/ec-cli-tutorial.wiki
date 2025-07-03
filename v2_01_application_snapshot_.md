# Chapter 1: Application Snapshot

Welcome to the first chapter of our journey into the `ec` command-line tool! Before we can validate anything, we first need to answer a fundamental question: *what* are we validating? This is where the **Application Snapshot** comes in.

Imagine you're a quality inspector at a shipping dock. A large container arrives. Your job is to check its contents against a set of safety and quality rules. But how do you know what's supposed to be inside? You look at the **shipping manifest**. This document lists every single item in the container.

The Application Snapshot is the shipping manifest for your software.

### What is an Application Snapshot?

At its core, an **Application Snapshot** is a structured list of all the software components that make up your application. For `ec`, the most important components are container images. It's a simple declaration of "these are the images that I want to validate."

Here is what a very basic Application Snapshot looks like in JSON format:

```json
{
  "components": [
    {
      "name": "backend-api",
      "containerImage": "quay.io/my-org/backend-api:v1.2.0"
    },
    {
      "name": "frontend-ui",
      "containerImage": "quay.io/my-org/frontend-ui:v1.2.0"
    }
  ]
}
```

This simple structure tells the `ec` tool: "My application has two components, a backend and a frontend. Here are the exact container images for each. Please check them."

### How to Provide the Snapshot to `ec`

You can give this "manifest" to the `ec` tool in a few different ways, depending on your needs. Let's look at the most common ones.

#### 1. The Simplest Case: A Single Image

Often, you just want to check one image. You can do this with the `--image` flag.

```bash
ec validate image --image quay.io/my-org/backend-api:v1.2.0
```

When you do this, `ec` creates a minimal Application Snapshot for you behind the scenes, containing just that one component.

#### 2. The Realistic Case: A JSON File

Most real-world applications have more than one service. For these, you can put your component list in a file (e.g., `my-app.json`) and pass it to `ec` using the `--images` flag.

First, create the file `my-app.json`:
```json
{
  "components": [
    { "containerImage": "quay.io/my-org/backend-api:v1.2.0" },
    { "containerImage": "quay.io/my-org/frontend-ui:v1.2.0" }
  ]
}
```

Then, run the command:
```bash
ec validate image --images my-app.json
```

Now, `ec` knows it needs to validate both of those images. This is the most common and organized way to handle multi-component applications.

#### 3. The Quick-and-Dirty Case: Inline JSON

For scripting or quick tests, you might not want to create a separate file. You can provide the JSON directly on the command line, also with the `--images` flag.

```bash
ec validate image --images '{"components":[{"containerImage":"quay.io/my-org/backend-api:v1.2.0"}]}'
```
This is handy, but for anything more than one component, a file is usually easier to read and manage.

### Under the Hood: How `ec` Processes the Snapshot

When you run `ec validate image`, what happens to your input? Let's trace the journey of your Application Snapshot.

First, `ec` needs to figure out where the list of images is coming from. It could be a single `--image` flag, a file path, or an inline JSON string.

```mermaid
sequenceDiagram
    participant User
    participant ec CLI
    participant SnapshotParser as applicationsnapshot package
    participant Registry

    User->>ec CLI: ec validate image --images my-app.json
    ec CLI->>SnapshotParser: DetermineInputSpec("my-app.json")
    SnapshotParser->>SnapshotParser: Read and parse my-app.json
    SnapshotParser->>Registry: Check image quay.io/my-org/backend-api
    Registry-->>SnapshotParser: It's an image for amd64
    SnapshotParser->>Registry: Check image quay.io/my-org/frontend-ui
    Registry-->>SnapshotParser: It's an index for amd64, arm64
    SnapshotParser->>SnapshotParser: Expand frontend-ui into two components
    SnapshotParser-->>ec CLI: Return final list of 3 components
```

You might have noticed the "expand" step in the diagram. If an image is a *multi-platform image* (an "image index" in container terms), `ec` will automatically expand it into its platform-specific children (e.g., for `amd64`, `arm64`, etc.). This ensures that **every variant** of your image is validated, leaving no stone unturned.

The code responsible for this lives in `internal/applicationsnapshot/input.go`.

```go
// From: internal/applicationsnapshot/input.go

// DetermineInputSpec figures out where the image list comes from.
func DetermineInputSpec(ctx context.Context, input Input) (*app.SnapshotSpec, error) {
	var snapshot snapshot
	// Check for the --images flag (either a file or inline JSON)
	if input.Images != "" {
		// ... logic to read file or parse string ...
		snapshot.merge(parsedSpec)
	}
	// Check for the --image flag
	if input.Image != "" {
		// ... logic to create a spec for one image ...
		snapshot.merge(imageSnapshot)
	}

	// Important: Expand multi-platform images into individual ones.
	expandImageIndex(ctx, &snapshot.SnapshotSpec)

	return &snapshot.SnapshotSpec, nil
}
```
This function consolidates all the different inputs into one standard `SnapshotSpec` object.

Finally, for each component in the final list, `ec` prepares a detailed JSON payload. This payload is the precise data that gets evaluated against the rules. It includes not only the image being checked but also the *entire snapshot*.

This is done in `internal/evaluation_target/application_snapshot_image/application_snapshot_image.go`.

```go
// From: internal/evaluation_target/application_snapshot_image/application_snapshot_image.go

// This struct defines the data passed to the policy engine.
type Input struct {
	Attestations []attestationData `json:"attestations"`
	Image        image             `json:"image"`
	AppSnapshot  app.SnapshotSpec  `json:"snapshot"`
}

// WriteInputFile creates the JSON payload for a single component.
func (a *ApplicationSnapshotImage) WriteInputFile(ctx context.Context) (string, []byte, error) {
	// ...
	input := Input{
		// ... other details like attestations ...
		Image: image{
			Ref: a.reference.String(),
		},
		// The entire snapshot is included for context!
		AppSnapshot: a.snapshot,
	}

	// ... marshal 'input' to a JSON file ...
	return inputJSONPath, inputJSON, nil
}
```

Including the full `AppSnapshot` is powerful. It allows rules to be written that say things like, "All backend services in this application must be built from the same source code repository." This context is crucial for holistic application validation.

### Conclusion

You've now learned about the most fundamental concept in `ec`: the **Application Snapshot**.

*   It's the **"what"** of validation—a manifest of software components.
*   You can provide it in several ways, from a single `--image` flag to a complete `--images` JSON file.
*   `ec` processes this snapshot to create a precise, context-rich input for the validation process.

Now that we know how to tell `ec` *what* to validate, our next step is to define the rules for that validation. This brings us to the heart of the system.

Next, we'll explore how to define the rules for our inspector in [Chapter 2: Policy Configuration](02_policy_configuration.md).

---

Generated by [AI Codebase Knowledge Builder](https://github.com/The-Pocket/Tutorial-Codebase-Knowledge)
