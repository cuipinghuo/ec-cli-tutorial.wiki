# Chapter 4: Tekton Tasks

In the [previous chapter](03_cli_command_structure_.md), we got comfortable with running `ec-cli` commands directly from our terminal. This is great for testing and local development, but it's not how we ensure security at scale. Manually running a command for every new software build is slow and prone to human error.

The real power of `ec-cli` is unleashed when it's integrated into an automated process. How do we make `ec-cli` a standard, repeatable step in our software delivery "assembly line"?

This is the problem that **Tekton Tasks** solve.

## What's the Big Idea?

Imagine your company builds software on a modern assembly line. This line, often called a CI/CD pipeline, automatically takes source code, builds it, tests it, and prepares it for release.

A **Tekton Task** for `ec-cli` is like a pre-built, certified "Quality and Security Check" station that you can easily slot into this assembly line.

Instead of figuring out how to install and run `ec-cli` yourself in every single pipeline, you can just say: "Add the official `ec-cli` security check here." The Task handles all the details for you. It's `ec-cli` in a box, ready for automation.

## What Does a Tekton Task Look Like?

A Tekton Task is defined in a YAML file. It describes the inputs it needs (its parameters) and the steps it will run. The `ec-cli` project provides a pre-made Task called `verify-enterprise-contract`.

Let's see how you would use this Task in a simple Tekton `PipelineRun`. This is like pressing the "start" button on a section of your assembly line.

```yaml
# A simple example of running our Task
apiVersion: tekton.dev/v1
kind: TaskRun
metadata:
  name: run-ec-validation
spec:
  taskRef:
    name: verify-enterprise-contract # The name of our "ec-cli in a box"
  params:
    - name: IMAGES
      value: '{"components":[{"containerImage":"quay.io/my-org/app:v1.2.3"}]}'
    - name: POLICY_CONFIGURATION
      value: 'my-namespace/my-company-policy'
    - name: STRICT
      value: "true"
```

This might look complex, but let's break it down into simple terms:

*   `taskRef`: This tells Tekton which "station" on the assembly line to use. Here, it's our `verify-enterprise-contract` task.
*   `params`: This is how we configure the station. Notice how these parameters look familiar?
    *   `IMAGES`: This is the **[Application Snapshot](01_application_snapshot_.md)**, telling the Task *what* to check. We're passing it as an inline JSON string.
    *   `POLICY_CONFIGURATION`: This is the **[Policy Configuration](02_policy_configuration_.md)**, telling the Task *how* to check it.
    *   `STRICT`: This is a flag to tell the Task to fail the build if the policy check doesn't pass.

When you run this, Tekton automatically creates a new, clean environment, pulls in the `ec-cli` tool, and runs it with the parameters you provided.

## Under the Hood: A Look Inside the "Box"

So how does this magic box work? The Task definition contains all the instructions. Let's peek inside the `verify-enterprise-contract.yaml` file to understand its core components.

First, let's visualize the process.

```mermaid
sequenceDiagram
    participant CI System
    participant Tekton
    participant ec-cli Task
    participant ec-cli Container

    CI System->>Tekton: Starts a Pipeline/TaskRun with parameters
    Tekton->>ec-cli Task: Reads the Task definition (YAML)
    ec-cli Task->>ec-cli Container: Creates a container and sets up steps
    ec-cli Container->>ec-cli Container: Runs `ec validate image --images ... --policy ...`
    ec-cli Container-->>Tekton: Reports success or failure
    Tekton-->>CI System: Pipeline succeeds or fails
```

The Task simply orchestrates the execution of the `ec-cli` command we already know, but in a standardized, containerized way.

### The Task Parameters (`params`)

The first part of the Task definition lists all the "dials and knobs" you can use to configure it.

```yaml
# From: tasks/verify-enterprise-contract/0.1/verify-enterprise-contract.yaml

spec:
  params:
    - name: IMAGES
      type: string
      description: |
        Spec section of an ApplicationSnapshot resource.
    - name: POLICY_CONFIGURATION
      type: string
      description: |
        Name of the policy configuration to use.
    # ... other parameters like PUBLIC_KEY, STRICT, etc.
```

This `params` section defines the inputs for our Task, like `IMAGES` and `POLICY_CONFIGURATION`. Each parameter has a name, type, and description.

### The Task Steps (`steps`)

This is the most important part. It defines the actual commands that will be run. Here is a simplified version of the `validate` step:

```yaml
# From: tasks/verify-enterprise-contract/0.1/verify-enterprise-contract.yaml

  steps:
    - name: validate
      image: quay.io/conforma/cli:latest # The container image with ec-cli
      command: [ec]
      args:
        - validate
        - image
        - "--images"
        - "$(params.IMAGES)" # Use the IMAGES parameter from above
        - "--policy"
        - "$(params.POLICY_CONFIGURATION)" # Use the POLICY parameter
        # ... other arguments like --strict, etc.
```

This step should look very familiar!

1.  `image`: It specifies the container image that has our `ec-cli` tool installed.
2.  `command`: The base command to run is `ec`.
3.  `args`: These are the arguments passed to the command. It's building the exact `ec validate image` command we learned about in the **[CLI Command Structure](03_cli_command_structure_.md)** chapter!

The magic is in how it uses `$(params.IMAGES)` and `$(params.POLICY_CONFIGURATION)`. Tekton replaces these placeholders with the `value` you provided in your `TaskRun`. This is how your inputs are passed from the pipeline definition down into the `ec-cli` command running inside the container.

## Conclusion

You've now seen how to take `ec-cli` from a manual command-line tool to a fully automated security gate in a CI/CD pipeline.

*   **Tekton Tasks** are pre-packaged, reusable components that run `ec-cli` in a standardized way.
*   They act as a "security check" station on your software assembly line (CI/CD pipeline).
*   You configure the Task using `params` like `IMAGES` and `POLICY_CONFIGURATION`, which map directly to `ec-cli` command-line flags.
*   Under the hood, the Task is just a YAML file that defines the steps to run `ec-cli` inside a container.

Now that we know how to run policies, it's time to dive deeper into how those policies are written. What gives them their power? The answer lies in special functions available within the policy language itself.

**Next:** [Chapter 5: Rego Built-in Functions](05_rego_built_in_functions_.md)

---

Generated by [AI Codebase Knowledge Builder](https://github.com/The-Pocket/Tutorial-Codebase-Knowledge)