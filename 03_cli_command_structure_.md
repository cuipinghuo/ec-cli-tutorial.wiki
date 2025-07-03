# Chapter 3: CLI Command Structure

In the previous chapters, we learned how to prepare our inputs for `ec-cli`. We created the "what to check"—the **[Application Snapshot](01_application_snapshot_.md)**—and the "how to check it"—the **[Policy Configuration](02_policy_configuration_.md)**.

Now, it's time to look at the tool itself. How do we tell `ec-cli` what we want it to *do*? Do we want it to validate an image? Or maybe just inspect a policy file to see what's inside?

This is where the command-line interface (CLI) structure comes in. It's the user's entry point to all of the tool's functionality.

## What's the Big Idea?

Imagine you're sitting in a car. You have a steering wheel to direct it, a gas pedal to make it go, and a brake to make it stop. You also have other controls on the dashboard: headlights, windshield wipers, and the radio. Each button and switch has a clear, single purpose.

`ec-cli` is designed in the same way. The main `ec` command is like your dashboard. It has several "buttons"—subcommands like `validate`, `inspect`, and `track`—that each perform a specific action.

*   `ec validate`: The main engine. This is the "gas pedal" that runs the full check.
*   `ec inspect`: The diagnostic tool. This is like checking your tire pressure or oil level.
*   `ec track`: The record keeper. This is like your car's trip log.

This clear separation of concerns makes the tool predictable, easy to learn, and easy for developers to add new features to in the future.

## Exploring the Dashboard: Key Subcommands

The best way to see what `ec-cli` can do is to ask it for help. Running a command with the `--help` flag is a great way to explore.

```bash
ec --help
```

This will show you a list of all the main commands available. Let's look at the most important ones.

### `validate`: The Core Action

This is the command you'll use most often. Its job is to perform a full validation. As we saw in the previous chapters, it has its own subcommand, `image`, for validating container images.

```bash
# This is the full command structure we've been using
ec validate image --images my-app.yaml --policy my-policy.yaml
```

Here, `ec` is the main program, `validate` is the action we want to perform, and `image` is the specific *type* of validation we're running.

### `inspect`: Look Before You Leap

Sometimes you don't want to run a full validation. You just want to understand what a policy file contains. The `inspect` command is for this. For example, you can use it to see the rules inside a policy.

```bash
# Ask ec-cli to inspect a policy and show its contents
ec inspect policy --policy my-policy.yaml
```

This is very useful for debugging or just learning how a particular policy is constructed without having to run a full, and potentially slow, validation process.

### `track`: Keeping a Record

The `track` command is used for recording information about your software releases. It helps create a traceable history of what components were included in a release bundle.

```bash
# Track a bundle of release policies
ec track bundle --bundle quay.io/enterprise-contract/ec-release-policy:latest
```

This is more of an advanced feature used in automation pipelines to maintain compliance records.

## Under the Hood: Built with Cobra

How does `ec-cli` organize all these commands and subcommands so neatly? It uses a popular Go library called **Cobra**. Cobra helps developers build powerful and modern command-line applications with a clear, nested structure.

The basic idea is to create a "root" command (`ec`) and then add other commands to it. Let's see how this looks in the code.

```mermaid
graph TD
    A[main.go: `cmd.Execute()`] --> B(cmd/root.go: `RootCmd`);
    B --> C(cmd/validate/validate.go: `ValidateCmd`);
    B --> D(cmd/inspect/inspect.go: `InspectCmd`);
    B --> E(cmd/track/track.go: `TrackCmd`);
    C --> F(cmd/validate/image.go: `validateImageCmd`);
```

This diagram shows the hierarchy. `main.go` starts everything by executing the `RootCmd`. This root command knows about all the top-level subcommands like `validate`, `inspect`, and `track`. The `validate` command, in turn, knows about its own subcommands, like `image`.

Let's peek at the code that wires this all together.

### `cmd/root.go`: Assembling the Main Commands

The file `cmd/root.go` is where the top-level commands are added to our `ec` "dashboard."

```go
// From: cmd/root.go

func AddCommandsTo(cmd *cobra.Command) {
	// Each "AddCommand" call adds a new "button" to our CLI
	cmd.AddCommand(fetch.FetchCmd)
	cmd.AddCommand(inspect.InspectCmd)
	cmd.AddCommand(track.TrackCmd)
	cmd.AddCommand(validate.ValidateCmd)
	// ... and others
}
```

This `AddCommandsTo` function is very straightforward. It takes the main `RootCmd` and attaches each subcommand (like `inspect.InspectCmd`, `track.TrackCmd`, etc.) to it.

### `cmd/validate/validate.go`: Adding Nested Commands

Now, let's go one level deeper. The `validate` command has its own subcommand, `image`. How is that added?

```go
// From: cmd/validate/validate.go

func init() {
	// The ValidateCmd is the parent for all "validate" actions
	ValidateCmd = NewValidateCmd()

	// Add the "image" subcommand to the "validate" command
	ValidateCmd.AddCommand(validateImageCmd(image.ValidateImage))
	// ... potentially other validation subcommands could be added here
}
```

This follows the exact same pattern! An `init` function creates the `ValidateCmd` and then uses `AddCommand` to attach the `validateImageCmd` to it. This creates the `ec validate image` structure we've been using.

This clean, modular approach makes it easy to understand the CLI's capabilities just by looking at the file structure in the `cmd/` directory. Each folder corresponds to a command, and the code inside defines its behavior and any subcommands it might have.

## Conclusion

You've just toured the `ec-cli` "dashboard"! You now know:

*   `ec-cli` is organized into a clear structure of **commands** (`validate`, `inspect`) and **subcommands** (`image`).
*   This structure is built using the **Cobra** library, which makes the tool easy to explore using the `--help` flag.
*   The main commands correspond to the primary actions you can perform, from validating software to inspecting policies.
*   The code for the CLI is neatly organized in the `cmd/` directory, mirroring the command structure itself.

So far, we've focused on running `ec-cli` from our local terminal. But its real power shines when used in automated CI/CD pipelines. How do we integrate these validation checks into a system like Tekton?

**Next:** [Chapter 4: Tekton Tasks](04_tekton_tasks_.md)

---

Generated by [AI Codebase Knowledge Builder](https://github.com/The-Pocket/Tutorial-Codebase-Knowledge)