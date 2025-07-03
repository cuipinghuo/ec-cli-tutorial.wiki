# Chapter 5: Tekton Integration

In the last chapter, [Policy Evaluation Engine](04_policy_evaluation_engine_.md), we peered into the engine room of `ec` and saw how it uses OPA and Rego to make a final verdict on our images. All of our examples so far have involved running the `ec` command manually from our own computers. This is great for testing a policy or checking a single image.

But the real power of Enterprise Contract is automation. How do we ensure *every single change* to our software is checked, without a human ever having to remember to run the command?

This is where CI/CD (Continuous Integration / Continuous Deployment) comes in. Think of it like a modern car factory's assembly line. Instead of workers manually checking each part, there are automated quality control stations. As each car frame moves down the line, it automatically passes through a station that scans, measures, and verifies it. If a defect is found, the line stops, and an alert is raised.

Conforma is designed to be one of these automated quality control stations for your software assembly line. This is achieved through integration with **Tekton**.

### What is Tekton?

**Tekton** is a powerful and flexible framework for creating CI/CD pipelines, right inside Kubernetes. A pipeline is just a series of steps (called `Tasks`) that need to be run in a specific order. For example:

1.  Clone the source code.
2.  Build a container image.
3.  **Verify the new image against our company policy.**
4.  Push the image to a registry.

To make step #3 incredibly easy, the `ec` project provides a pre-built **Tekton Task** that wraps the `ec validate image` command. This means a pipeline author doesn't need to know the details of `ec`; they just need to add our "quality control" task to their pipeline.

### Anatomy of the `verify-enterprise-contract` Task

Let's look at a simplified version of the `verify-enterprise-contract` Tekton Task definition. It's a YAML file that describes a reusable step.

```yaml
# A simplified view of a Tekton Task definition
apiVersion: tekton.dev/v1
kind: Task
metadata:
  name: verify-enterprise-contract
spec:
  description: Verify the enterprise contract is met
  params:
    - name: IMAGES
      description: A JSON string of the Application Snapshot.
    - name: POLICY_CONFIGURATION
      description: The policy to use for validation.
  # ... other parameters ...
```

This first part defines the "dials and switches" for our task. Notice the `params` (parameters). These should look familiar! They are the Tekton equivalent of the `--images` and `--policy` flags we learned about in previous chapters. They allow a pipeline to tell the task *what* to check and *how* to check it.

Now, let's see how those parameters are used.

```yaml
# Continuing the simplified Task definition
spec:
  # ... params from above ...
  steps:
    - name: validate
      image: quay.io/conforma/cli:latest # The task runs using the ec CLI image!
      command: [ec]
      args:
        - validate
        - image
        - "--images"
        - "$(params.IMAGES)" # Tekton substitutes the parameter value here
        - "--policy"
        - "$(params.POLICY_CONFIGURATION)" # And here
        - "--strict=true"
```

The `steps` section defines the actual commands to run. This task has one simple step:
1.  It uses the `quay.io/conforma/cli:latest` container image.
2.  Inside that container, it runs the `ec validate image` command.
3.  It passes the values from the `IMAGES` and `POLICY_CONFIGURATION` parameters directly to the `--images` and `--policy` flags.

The `$(params.IMAGES)` syntax is Tekton's way of saying "take the value given for the `IMAGES` parameter and put it here."

So, this Tekton Task is a convenient, reusable wrapper around the exact same CLI command we've been using all along!

### Using the Task in a Pipeline

Now, let's see our "quality station" in action on the assembly line. Here is a simplified example of a Tekton `Pipeline` that builds an image and then immediately verifies it.

```yaml
# A simple pipeline showing the build and verify steps
apiVersion: tekton.dev/v1
kind: Pipeline
metadata:
  name: build-and-verify-pipeline
spec:
  tasks:
  - name: build-the-image
    taskRef: { name: buildah } # A standard task that builds images
    # ... parameters for building ...

  - name: verify-the-image
    runAfter: [build-the-image] # This task runs after the build is done
    taskRef:
      name: verify-enterprise-contract # Our ec task!
    params:
      - name: IMAGES
        # The output from the build task becomes the input for our verify task!
        value: '{"components":[{"containerImage":"$(tasks.build-the-image.results.IMAGE_URL)"}]}'
      - name: POLICY_CONFIGURATION
        value: "enterprise-contract-service/default"
```

This is where the magic of automation happens.

1.  The `build-the-image` task runs and produces a new container image. Tekton stores the URL of this new image in a result variable called `$(tasks.build-the-image.results.IMAGE_URL)`.
2.  The `verify-the-image` task runs next.
3.  Tekton takes the image URL from the first task's output and substitutes it into the `IMAGES` parameter for our `ec` task.
4.  Our task then runs `ec validate image --images '{"components":[...]}'`, automatically checking the brand-new image against the policy.

If the `ec` validation fails (because we set `--strict=true`), the entire pipeline stops, preventing a non-compliant image from ever being released. The assembly line has been halted by the quality control station!

### Under the Hood: How the Tasks are Built

You might wonder, how is the `verify-enterprise-contract` task itself created and distributed? The `ec` project uses its own CI/CD pipeline to build and publish its Tekton tasks.

The key concept is a **Tekton Bundle**. A bundle is a special container image that packages up one or more Task YAML files, making them easy to share and reference.

The `ec` CI/CD pipeline (you can see it in `.tekton/cli-main-push.yaml`) has a special step for this.

```mermaid
sequenceDiagram
    participant Pipeline as ec's own CI/CD Pipeline
    participant TknBundleTask as build-tekton-bundle Task
    participant TaskYAML as verify-enterprise-contract.yaml
    participant ECCLI as ec CLI image
    participant Registry as OCI Registry

    Pipeline->>Pipeline: 1. Builds the ec CLI Go code into an image
    Pipeline->>TknBundleTask: 2. Run task to build the bundle
    TknBundleTask->>TaskYAML: 3. Read task definition YAML
    TknBundleTask->>ECCLI: 4. Get reference to the new ec CLI image
    TknBundleTask->>TknBundleTask: 5. Combine YAML with image ref
    TknBundleTask->>Registry: 6. Push new Tekton Bundle image
```

Here's a simplified look at the task that does this bundling work:

```yaml
# A simplified view of the task that BUILDS our verification task
- name: build-tekton-bundle
  params:
    # The input is the raw YAML file for our task
    - name: CONTEXT
      value: tasks/verify-enterprise-contract/0.1/verify-enterprise-contract.yaml
    # The image that will be used inside the task's steps
    - name: STEPS_IMAGE
      value: $(tasks.build-container.results.IMAGE_URL)@$(tasks.build-container.results.IMAGE_DIGEST)
  taskRef:
    name: tkn-bundle # A utility task that creates bundles
```

This process takes the raw task YAML, injects the exact version of the `ec` CLI image that was just built, and packages it all together into a bundle. This bundle is then pushed to a container registry (like `quay.io/conforma/tekton-task`), where anyone's pipeline can then easily use it.

### Conclusion

You've now seen how `ec` graduates from a manual command-line tool to a fully automated compliance guard in a modern CI/CD environment.

*   `ec` is designed for **CI/CD** and integrates seamlessly with **Tekton**.
*   It provides a `verify-enterprise-contract` **Tekton Task** that acts as an automated quality-control gate.
*   This task is a simple wrapper around the `ec validate image` command, using parameters that map directly to the CLI flags.
*   Pipelines can chain tasks together, feeding the output of a build step directly into the `ec` verification step.
*   The `ec` project even "dogfoods" its own automation, using a Tekton pipeline to build and publish its own tasks as a **Tekton Bundle**.

Our automated assembly line is now in place. It builds our software and verifies it automatically. But how can we be sure our quality control station itself is working correctly? How do we test our policies to make sure they catch bad things but allow good things?

Next, we'll explore how to build confidence in our rules in [Chapter 6: Acceptance Testing Framework](06_acceptance_testing_framework_.md).

---

Generated by [AI Codebase Knowledge Builder](https://github.com/The-Pocket/Tutorial-Codebase-Knowledge)
