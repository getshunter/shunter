# Your first Flowbook

A Flowbook is YAML: it contains variables and one or more Flows, each with an ordered task list.

## Start with an AI agent

Open your project in your coding agent, copy this prompt, and replace the goal with what you want to build, test, or package. The [agent authoring guide](for-agents.md) explains the Flowbook format and links to the schema and task reference.

```text title="Starter prompt for a new Flowbook" wrap
Read the Shunter Flowbook authoring guide:
https://github.com/getshunter/shunter/blob/main/docs/for-agents.md

Draft a build.flowbook for this repository.
Goal: [Describe what you want to build, test, or package.]
Reuse the project's existing commands as separate tasks. Follow the Flowbook
schema and tell me what tools or setup I'll need before I run it.
```

Open the draft in Shunter to review the tasks and their commands. If you already have a CI workflow you want to preserve, use the [CI migration prompt](agent-migration-prompt.md).

## Write a Flowbook by hand

Start by creating `build.flowbook`:

```yaml
variables:
  - group: Build
    values:
      - name: Configuration
        value: Debug
flows:
  - id: build
    name: Build
    tasks:
      - id: configure
        type: run-command
        properties:
          command: cmake -S . -B build
          working-directory: ${FlowbookDir}
```

This defines a `Configuration` variable and runs CMake from the Flowbook's directory. Expand a variable with `${Configuration}` in a property. For environment variables, use the Flowbook or task `environment` list:

```yaml
environment:
  - name: BUILD_LABEL
    value: local
```

The runner passes this environment entry to processes started by that Flow or task. An empty value removes an inherited environment variable. Both key-value maps (`KEY: value`) and `- name / value` lists are accepted at Flow and task level.

## Run it

Validate before running:

```sh
shunt validate build.flowbook
shunt run build.flowbook --var Configuration=Release
```

`--var` overrides a Flowbook variable for that run. Repeat it for multiple variables. Commands run in the current environment and have the current user's permissions, so review Flowbooks before running them.

## Add build, test, and package steps

The [CMake starter sample](../samples/cmake-starter/build.flowbook) is a small complete CMake/C++ project. Its Flow sets `working-directory: ${FlowbookDir}` once at the Flow level, omits explicit task `name` fields so Shunter generates default names, and uses `comment` tasks to label each step:

```yaml
flows:
  - id: build
    name: Build and test
    description: Configure the CMake project, build the C++ target, and run CTest.
    working-directory: ${FlowbookDir}
    tasks:
      - id: label-configure
        type: comment
        name: Configure CMake
        properties:
          comment: Configure CMake
      - id: configure
        type: run-command
        properties:
          command: cmake -S . -B build
          captured-output-variable: ConfigureOutput
      - id: spacer-before-compile
        type: comment
        properties:
          comment: ''
      - id: label-compile
        type: comment
        name: Build the C++ target
        properties:
          comment: Build the C++ target
      - id: compile
        type: run-command
        properties:
          command: cmake --build build --config ${Configuration}
          environment:
            CMAKE_BUILD_PARALLEL_LEVEL: "2"
      - id: spacer-before-test
        type: comment
        properties:
          comment: ''
      - id: label-test
        type: comment
        name: Run CTest
        properties:
          comment: Run CTest
      - id: test
        type: run-command
        properties:
          command: ctest --test-dir build -C ${Configuration} --output-on-failure
```

`working-directory` is specific to `run-command`. Put task settings, including common settings such as `environment` and `on-failure`, under `properties`. Use `captured-output-variable` to store captured process output in a Flowbook variable. A task's own result, such as a temporary directory path, uses that task type's `output-variable` property. `on-failure` controls what happens if a task fails: `Stop` (default) stops the enclosing sequence and fails the run, `ContinueAndFail` runs later tasks while still failing the run (ideal for independent checks), and `ContinueAndIgnore` runs later tasks without failing the run.

Use another `run-command` for packaging, or use a core task such as **Publish Artifact** to stage selected files for CI collection. See the [task reference](tasks.md) and [Flowbook format](format.md) for other task types and common properties.

## Script-based projects

The [Node starter sample](../samples/node-starter/build.flowbook) uses `npm install`, `npm test`, and `npm pack` with no third-party dependencies. It demonstrates a script project without relying on a Shunter-specific package manager task. For Python, the same `run-command` task can invoke your project's environment, for example `python -m pytest`.

The existing [control-flow sample](../samples/control-flow.flowbook) shows an `if` branch, task groups, Flow calls, and error handling. Use it when your build needs conditional steps. See [Running in CI](ci.md) to run the same Flowbook in a provider job.

<!-- SCREENSHOT: a Flowbook with configure, build, and test tasks in the editor -->
