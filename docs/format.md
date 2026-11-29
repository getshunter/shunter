# Flowbook format

A Flowbook is a YAML document describing named Flows and their ordered tasks. Tasks can call other workflows, use variables and environment entries, and declare outputs. The runner validates a document before execution. The schema is published at [schema/flowbook.schema.json](../schema/flowbook.schema.json).

```yaml
variables:
  - group: Build
    values:
      - name: Configuration
        value: Debug
        sensitive: false
flows:
  - id: prepare
    name: Prepare
    tasks:
      - id: inspect
        type: run-command
        properties:
          command: cmake --list-presets
  - id: build
    name: Build
    environment:
      - name: BUILD_LABEL
        value: local
    tasks:
      - id: configure
        type: run-command
        properties:
          command: cmake -S . -B build
      - id: parallel-checks
        type: parallel
        properties:
          max-parallel: 2
          fail-fast: true
        children:
          - id: compile
            type: run-command
            properties:
              command: cmake --build build
          - id: inspect-again
            type: run-command
            properties:
              command: cmake --list-presets
      - id: prepare-first
        type: run-flow
        properties:
          flow: prepare
```

Variable values are strings. Declared Flowbook variables are non-mutable by default; set `mutable: true` on a declaration to allow tasks (such as `set-variable`, output capture, or Python scripts) to assign it during execution (older Flowbooks using the legacy `immutable: false` spelling are still accepted when loading). `${Name}`, `$env{NAME}` and `$settings{key}` expand in run-command commands, task environment values, conditions, and other documented value properties. `$${` escapes a variable opener: `$${name}` and `$${targets[@]}` reach the shell as `${name}` and `${targets[@]}`, and the text after that opener is not expanded. A `$` before the escape is ordinary text, and there is no escape for an escape, so `$$${A}` yields `$${A}`. Only `${` is escapable: `$$env{NAME}` is `$` followed by the environment value, and `$$settings{key}` is `$` followed by the setting. `$${settings.x}` stays the literal text `${settings.x}`. Inline PowerShell and Python script bodies pass through verbatim; pass values through task `environment` and read `$env:NAME` in PowerShell or `os.environ["NAME"]` in Python. Use `sensitive: true` for secret values; do not store real credentials in a committed file. Environment declarations use names and values. A `run-flow` task calls another Flow by ID or name. `parallel` accepts bounded leaf tasks; see [known limitations](known-limitations.md).

An `if` or `else-if` task's `condition` is evaluated as a Python expression. Its result is tested for truth. Flow variables are strings available through `variables.get("Name")`; for example, `variables.get("Configuration") == "Release"`. The expression also receives `env`, `task`, `workflow`, and `flow`, plus Python built-ins. `${Name}` tokens in the condition are expanded before expression evaluation.

## Task properties

Every task setting belongs in that task's `properties` mapping. This includes
common settings such as `enabled`, `stop-on-failure`, `environment`,
`timeout-seconds`, `artifacts`, and output capture. Keep task identity (`id`,
`type`, and optional `name`) and child structure (`children`) alongside the
`properties` mapping.

```yaml
tasks:
  - id: configure
    type: run-command
    properties:
      command: cmake -S . -B build
      environment:
        BUILD_MODE: Debug
      stop-on-failure: false
      captured-output-variable: ConfigureOutput
  - id: prepare-workspace
    type: temporary-directory
    properties:
      output-variable: WorkspaceDir
```

Use `captured-output-variable` for a process task's captured output. The
`output-variable` key remains task-specific and stores results produced by
tasks such as `temporary-directory`, `read-data-value`, or `extract-text`.
Consult the schema for which common settings apply to each task type.

## Task types

Task types are declared by the task schema and generated task definitions:

`comment`, `run-command`, `create-directory`, `check-file-directory`, `delete-directory`, `create-text-file`, `run-python`, `set-variable`, `construct-path`, `get-path-component`, `if`, `else-if`, `else`, `copy-files`, `try`, `catch`, `finally`, `git-command`, `run-powershell`, `fail`, `export-log`, `run-flow`, `fail-if`, `group`, `delete-files`, `read-data-value`, `write-data-value`, `create-archive`, `extract-archive`, `download-file`, `publish-artifact`, `for-each`, `parallel`, `calculate-file-hash`, `write-checksums`, `verify-checksums`, `create-directory-manifest`, `verify-directory-manifest`, `compare-directories`, `read-repository-state`, `check-process-startup`, `read-file-metadata`, `read-test-report`, `extract-text`, `validate-data`, `compare-data`, and `temporary-directory`.

See the [basic sample](../samples/basic.flowbook), [control-flow sample](../samples/control-flow.flowbook), and [debugger sample](../samples/debugger.flowbook). The basic sample assumes a configured CMake project with a `build/` directory in the current working directory; control-flow and debugger run without that project. Run a sample with `shunt run samples/basic.flowbook`; select a Flow with `--flow <id-or-name>`.

The full [JSON Schema](../schema/flowbook.schema.json) uses `$id` `https://shunter.dev/schemas/flowbook.schema.json`. That identifier is not a claim that `shunter.dev` serves the schema. The public copy is byte-identical to `schemas/flowbook.schema.json` today, but no check currently enforces that.

## Working directories

Set a Flow's `working-directory` to `${FlowbookDir}` when its tasks should start from the directory containing the Flowbook. A task-level `working-directory` overrides that default. When the Flow has a default, a relative task-level directory is resolved under the Flow default; an absolute path is used as given. Without a Flow default, a relative task-level directory remains relative to the directory where `shunt` was started.

## Compatibility policy

Preview: the Flowbook format may change between preview releases; breaking changes will be listed in CHANGELOG.md.
