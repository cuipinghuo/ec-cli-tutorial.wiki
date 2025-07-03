# Chapter 1: Application Snapshot

Welcome to the `ec-cli` tutorial! We're excited to help you get started. In this first chapter, we'll explore the most fundamental concept you'll need: the **Application Snapshot**.

## What's the Big Idea?

Imagine you're a security engineer. A new version of your company's main application is ready for release. Your job is to make sure every part of it is secure and compliant before it goes live. But how do you even begin? The application isn't just one thing; it's made up of many different container images, each a potential point of failure.

How do you tell a tool like `ec-cli`, "Here is the complete list of everything I need you to check"?

This is the exact problem the **Application Snapshot** solves. It's a simple list that describes all the pieces of your application at a specific moment in time.

Think of it like a recipe for a cake. The recipe lists all the ingredients you need: flour, sugar, eggs, etc. The Application Snapshot is the recipe for your software release, and the ingredients are your container images.

`ec-cli` takes this "recipe" as its main input. It reads the list, looks at each "ingredient" (component), and checks it against your security rules.

## What Does a Snapshot Look Like?

An Application Snapshot is just a structured text file, usually written in YAML or JSON. It's designed to be easy for both humans to read and machines to parse.

Here’s a very simple example of an Application Snapshot in a file named `my-app.yaml`:

```yaml
components:
  - name: "My Web Frontend"
    containerImage: "quay.io/my-org/frontend:v1.2.0"
  - name: "User Database"
    containerImage: "quay.io/my-org/database:v1.1.0"
```

Let's break this down:
*   `components`: This is the main list of all the parts of our application.
*   Each item in the list is a component, with two key pieces of information:
    *   `name`: A human-friendly name, like "My Web Frontend".
    *   `containerImage`: The exact location of the container image to check, including its tag (e.g., `v1.2.0`).

This file is the "what to check." In the next chapter, we'll learn about the **[Policy Configuration](02_policy_configuration_.md)**, which tells `ec-cli` "how to check it."

## How to Provide a Snapshot to `ec-cli`

You have a few easy ways to give `ec-cli` your list of components to validate.

### 1. The Simplest Case: A Single Image

Often, you just want to check one image. You don't even need to create a file! You can use the `--image` flag.

```bash
ec validate image --image "quay.io/my-org/frontend:v1.2.0"
```

When you do this, `ec-cli` creates an Application Snapshot in its memory with just that one component.

### 2. The Most Common Case: A Snapshot File

For a real application with multiple components, you'll use a file like the `my-app.yaml` we saw earlier. You can pass it to `ec-cli` using the `--images` flag.

```bash
ec validate image --images my-app.yaml
```

This tells `ec-cli` to read your file and validate every component listed inside.

### 3. For Automation: Inline JSON

Sometimes, especially in scripts, it's easier to pass the snapshot content directly without creating a file. You can provide the snapshot as a JSON string.

```bash
ec validate image --images '{"components":[{"containerImage":"quay.io/my-org/frontend:v1.2.0"}]}'
```

This is great for CI/CD pipelines where generating a temporary file might be inconvenient.

## Under the Hood: How `ec-cli` Reads Your Input

So what happens when you run one of these commands? Let's follow the journey of your input.

First, let's visualize the high-level flow when you run `ec validate image --images my-app.yaml`.

```mermaid
sequenceDiagram
    participant User
    participant CLI
    participant DetermineInputSpec
    participant Filesystem

    User->>CLI: Runs `ec validate image --images my-app.yaml`
    CLI->>DetermineInputSpec: Processes flags and asks to build the snapshot
    DetermineInputSpec->>Filesystem: Reads the content of `my-app.yaml`
    Filesystem-->>DetermineInputSpec: Returns YAML content
    DetermineInputSpec-->>CLI: Parses YAML and returns a structured list of components
    CLI->>User: Begins validating each component...
```

The magic happens inside a function called `DetermineInputSpec`, located in `internal/applicationsnapshot/input.go`. Its job is to figure out what you want to validate based on the flags you provided.

Let's look at a simplified piece of its code that handles the `--images` flag.

```go
// From: internal/applicationsnapshot/input.go

func DetermineInputSpec(ctx context.Context, input Input) (*app.SnapshotSpec, error) {
    // ...
	if input.Images != "" {
		// Try to read the value as a file path first.
		content, err := afero.ReadFile(fs, input.Images)
		if err != nil {
			// If it's not a file, assume it's inline JSON/YAML.
			content = []byte(input.Images)
		}

		// Parse the content into a structured snapshot.
		file, err := readSnapshotSource(content)
        // ...
	}
    // ...
```

This code is quite clever. It first tries to treat the value of `--images` as a file path. If that fails (because the file doesn't exist), it assumes you gave it an inline string of JSON or YAML. Either way, it ends up with the content, which it then parses into the internal `SnapshotSpec` structure.

What if you just use the `--image` flag? The code handles that too.

```go
// From: internal/applicationsnapshot/input.go

	// ...
	if input.Image != "" {
		// Create a snapshot spec with just one component.
		imageSnapshot := app.SnapshotSpec{
			Components: []app.SnapshotComponent{
				{
					ContainerImage: input.Image,
				},
			},
		}
		// ... merge it with any other inputs ...
	}
    // ...
```
As you can see, `ec-cli` always works with an Application Snapshot. Even if you provide a single image, it converts it into a snapshot with one item before starting the validation process. This keeps the rest of the logic simple and consistent.

## Conclusion

You've just learned about the most important input to `ec-cli`: the **Application Snapshot**.

*   It's a simple **list of components** (like container images) that make up your application.
*   It acts as the "**what to check**" for the validation process.
*   You can provide it as a **single image**, a **YAML/JSON file**, or an **inline string**.

Now that you know how to tell `ec-cli` *what* to check, you're ready to learn how to define the rules for *how* it gets checked.

Let's move on to the next chapter to explore how policies are defined.

**Next:** [Chapter 2: Policy Configuration](02_policy_configuration_.md)

---

Generated by [AI Codebase Knowledge Builder](https://github.com/The-Pocket/Tutorial-Codebase-Knowledge)