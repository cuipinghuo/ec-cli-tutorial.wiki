# Chapter 3: CLI Commands

In the last two chapters, we learned about the two key ingredients for any validation check:
1.  The [Application Snapshot](01_application_snapshot_.md): The "what" to check (our list of images).
2.  The [Policy Configuration](02_policy_configuration_.md): The "how" to check (our rulebook and public keys).

Now, it's time to put it all together. How do we actually tell `ec` to take these ingredients and start the validation process? We use the command-line interface (CLI) itself.

Think of the `ec` tool as a powerful machine. The Application Snapshot and Policy are the raw materials you feed into it. The **CLI Commands** are the control panel for that machine. They are the buttons, switches, and dials you use to operate it.

### The Main Control: `ec validate image`

The most important "button" on our control panel is the `ec validate image` command. This is the primary command you will run to check your container images. It takes the two ingredients we've learned about and starts the validation engine.

Let's look at a complete command that uses everything we've discussed so far:

```bash
ec validate image \
  --image quay.io/my-org/backend-api:v1.2.0 \
  --policy my-company-policy.yaml \
  --strict
```

Let's break this down like a sentence:
*   `ec`: The name of our program.
*   `validate`: The main action we want to perform (the verb).
*   `image`: The specific thing we want to validate (the noun).
*   `--image ...`: A "dial" specifying the Application Snapshot.
*   `--policy ...`: A "dial" specifying the Policy Configuration.
*   `--strict`: A "switch" telling `ec` to exit with an error if the validation fails.

When you run this, `ec` will use `my-company-policy.yaml` to check the `backend-api` image and will tell you if it passed or failed.

### Under the Hood: How Commands are Built with Cobra

How does `ec` know what `validate`, `image`, or `--policy` mean? It's not magic! The project uses a popular Go library called [Cobra](https://cobra.dev/). Cobra is a framework for building powerful and modern command-line tools, just like `git` or `docker`.

Cobra helps developers define the structure of commands, subcommands, and flags without having to write tedious code to parse the user's input.

The entire command structure for `ec` is defined in the `cmd/` directory.

```mermaid
sequenceDiagram
    participant User
    participant Terminal
    participant main.go
    participant CobraLibrary as Cobra Library
    participant ValidateImageCmd as validate image Command

    User->>Terminal: ec validate image --image <url>
    Terminal->>main.go: Run the program
    main.go->>CobraLibrary: cmd.Execute()
    CobraLibrary->>CobraLibrary: Parse arguments ("validate", "image") and flags ("--image")
    CobraLibrary->>ValidateImageCmd: Execute the RunE function with parsed flags
    ValidateImageCmd->>ValidateImageCmd: Use flags to call internal logic
```

Let's trace the path from the moment you press Enter.

#### 1. The Entry Point: `main.go`

Every Go program starts in a function called `main`. The `main.go` file in this project is incredibly simple. Its only job is to kick off the Cobra command system.

```go
// From: main.go

package main

import "github.com/conforma/cli/cmd"

func main() {
	cmd.Execute()
}
```
This is like the power button for the entire machine. It tells Cobra, "Start listening for commands."

#### 2. The Root Command: `cmd/root.go`

Cobra organizes commands in a tree. The base of the tree is the `RootCmd`, which represents the `ec` command itself. Other commands, like `validate`, are added as children to this root.

```go
// From: cmd/root.go

// AddCommandsTo attaches all the child commands to a parent command.
func AddCommandsTo(cmd *cobra.Command) {
	cmd.AddCommand(validate.ValidateCmd)
	cmd.AddCommand(inspect.InspectCmd)
	cmd.AddCommand(track.TrackCmd)
	// ... and others
}
```
This `AddCommandsTo` function builds the main menu of our CLI, attaching `validate` and other top-level commands so Cobra knows they exist.

#### 3. The Subcommand: `cmd/validate/validate.go`

Just as `ec` is the parent of `validate`, the `validate` command is itself a parent to other, more specific commands like `image`.

```go
// From: cmd/validate/validate.go

func init() {
	// Attaches the "image" command to the "validate" command.
	ValidateCmd.AddCommand(validateImageCmd(image.ValidateImage))
}
```
This creates the `ec validate image` command path that we use.

#### 4. The Workhorse: `cmd/validate/image.go`

This file is where the `ec validate image` command is fully defined. It has three key parts:

**Part A: The Command Definition**
This defines the command's name, a short description, and, most importantly, the function to run when the command is called (`RunE`).

```go
// From: cmd/validate/image.go

func validateImageCmd(...) *cobra.Command {
	// ... (variable setup) ...
	cmd := &cobra.Command{
		Use:   "image",
		Short: "Validate conformance of container images",

		// This function is executed when you run "ec validate image"
		RunE: func(cmd *cobra.Command, args []string) error {
			// This is where the real work happens!
			// (We'll look at a simplified version of this logic below)
			return nil
		},
	}
	// ...
	return cmd
}
```

**Part B: Defining the Flags (the Dials and Switches)**
This is where we connect a command-line flag like `--policy` to a variable inside our Go program.

```go
// From: cmd/validate/image.go

// Inside the validateImageCmd function:
cmd.Flags().StringVarP(&data.policyConfiguration, "policy", "p", ...)
cmd.Flags().StringVarP(&data.imageRef, "image", "i", ...)
cmd.Flags().BoolVarP(&data.strict, "strict", "s", ...)
```
When Cobra sees `--policy my-policy.yaml`, it automatically puts the string `"my-policy.yaml"` into the `data.policyConfiguration` variable for us to use.

**Part C: The Execution Logic (`RunE`)**
The `RunE` function is the heart of the command. It's the code that gets executed after Cobra has parsed all the flags and arguments. It takes the variables that were filled by the flags and uses them to call the internal machinery.

Here is a simplified view of what happens inside `RunE`:

```go
// A simplified look at the logic inside RunE in cmd/validate/image.go

// 1. Get the Application Snapshot spec using the --images flag.
snapshotSpec, err := applicationsnapshot.DetermineInputSpec(data.images)
if err != nil { /* handle error */ }

// 2. Get the Policy configuration using the --policy flag.
policy, err := policy.NewPolicy(data.policyConfiguration)
if err != nil { /* handle error */ }

// 3. Loop through each component in the snapshot and validate it.
for _, component := range snapshotSpec.Components {
    // This is where it calls the core logic!
    result, err := validate(component, policy)
    printResult(result)
}
```
As you can see, the command's main job is to act as a bridge. It translates user-friendly command-line inputs into function calls to the internal abstractions like the [Application Snapshot](01_application_snapshot_.md) parser and the [Policy Configuration](02_policy_configuration_.md) loader.

### Conclusion

You've now seen how the user-facing part of `ec` is constructed.

*   **CLI Commands** are the user's "control panel" for the `ec` tool.
*   The project uses the **Cobra** library to easily define commands (`validate`), subcommands (`image`), and flags (`--policy`).
*   The main entry point is `main.go`, and the command structure lives in the `cmd/` directory.
*   The `RunE` function inside a command's definition is where the tool orchestrates the work, taking the user's input and passing it to the internal engines.

We've fed the machine our materials and pressed the "start" button. But what happens inside the machine's engine room? How are the rules from the policy *actually* applied to the data from the snapshot?

Next, we will dive into the core of the machine in [Chapter 4: Policy Evaluation Engine](04_policy_evaluation_engine_.md).

---

Generated by [AI Codebase Knowledge Builder](https://github.com/The-Pocket/Tutorial-Codebase-Knowledge)
