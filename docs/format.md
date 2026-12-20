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

- **Variables:** values are strings and non-mutable by default. Set `mutable: true` on a declaration to allow tasks (`set-variable`, output capture, or Python scripts) to reassign it during execution (legacy `immutable: false` is still accepted). Use `sensitive: true` for secret values; never store real credentials in a committed file.
- **Expansion & escaping:** `${Name}`, `$env{NAME}`, and `$settings{key}` expand in `run-command` commands, task environment values, conditions, and other documented value properties. Both `$env{NAME:-default}` and `$settings{key:-default}` support fallback defaults (used when an environment variable is unset/empty, or when a machine setting is absent; defaults may contain colons such as Windows paths or nested `${Name}` references). `$${` escapes `${` (`$${name}` reaches the shell as `${name}`); `$$${A}` yields `$${A}`. Only `${` is escapable, so `$$env{NAME}` and `$$settings{key}` still expand after the leading `$`, while `$${settings.x}` stays literal text.
- **Inline scripts:** PowerShell and Python script bodies pass through verbatim. Pass values through task `environment` and read `$env:NAME` in PowerShell or `os.environ["NAME"]` in Python.
- **Flows & concurrency:** `run-flow` calls another Flow by ID or name. `parallel` runs bounded leaf tasks concurrently; see [known limitations](known-limitations.md).
- **Conditions:** prefer `mode: Compare` on `if`, `else-if`, and `fail-if` tasks whenever a single comparison suffices (`Equals`, `NotEquals`, `Contains`, `NotContains`, `Matches`, `Exists`, `NotExists`, `Empty`, `NotEmpty`, `IsTrue`, `IsFalse`). `Compare` evaluates natively without starting Python and avoids quoting issues when `${Name}` expands to empty strings, quotes, or Windows paths. Reserve `mode: Python` (the schema default when `mode` is omitted) for compound boolean logic, multi-line parsing, or numeric comparisons. In Python mode, read Flow variables via `v.Name` (or `flow.vars.Name`, which returns `""` when unset) instead of interpolating `'${Name}'`, and use the built-in helpers `is_true(value)`, `is_false(value)`, `exists(path)`, and `has_line(text, line)` (also available on `flow.*`, alongside `variables`, `env`, `task`, `workflow`, and Python built-ins). `${Name}` tokens expand before evaluation.

## Task properties

Every task setting belongs in that task's `properties` mapping. This includes
common settings such as `enabled`, `on-failure`, `environment`,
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
      on-failure: ContinueAndIgnore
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

All built-in task types and their properties are listed in the [Task reference](tasks.md) and declared by the generated [Flowbook JSON Schema](../schema/flowbook.schema.json).

See the [debugger sample](../samples/debugger.flowbook), [control-flow sample](../samples/control-flow.flowbook), and [basic CMake sample](../samples/basic.flowbook). Run any sample with `shunt run <sample>.flowbook`, and select a Flow with `--flow <id-or-name>`.

The [JSON Schema](../schema/flowbook.schema.json) uses `$id` `https://shunter.dev/schemas/flowbook.schema.json` as its schema identifier.

## Working directories

Set a Flow's `working-directory` to `${FlowbookDir}` when its tasks should start from the directory containing the Flowbook. A task-level `working-directory` overrides that default. When the Flow has a default, a relative task-level directory is resolved under the Flow default; an absolute path is used as given. Without a Flow default, a relative task-level directory remains relative to the directory where `shunt` was started.

## Compatibility policy

Pre-1.0 format: the Flowbook format may change between 0.x releases; breaking changes are listed in CHANGELOG.md.
