# Shunter guide for AI agents

Use this page as the entry point when authoring or migrating Flowbooks. The schema is authoritative; do not guess keys. Use `<path-to-shunt> schema` to print the schema from your downloaded runner, or read the published Flowbook schema linked from the documentation site. See [machine settings](machine-settings.md) for machine-specific tools. Invoke the runner using the path where you installed or downloaded it; it need not be on `PATH`.

## Authoring checklist

- Read [Flowbook format](format.md), the [task reference](tasks.md), [known limitations](known-limitations.md), and the [CLI reference](cli.md). Pick the closest [migration gallery example](migration-examples/README.md) and copy its structure and style. Keep its wrapper beside the original CI configuration.
- When a CI step or package script chains independent checks and tests, split lint, format and typecheck from tests into separate tasks that call the tools directly (for example `npx xo`, `npx tsc --noEmit`, `npx ava`, or `ruff check`). For tox or nox matrices, use one task per environment (`tox -e lint`, `tox -e tests`) and flag check environments; call tools directly only when CI itself does. Set `stop-on-failure: false` and `fail-run-on-failure: true` on each check task. This is allowed and does not change upstream semantics: Shunter reports every failure in one run, while a chained CI script stops at the first. Keep install, build and prerequisite steps at the default stop-on-failure behavior; explain the split in the labeling comment task's `properties.description`. When checks live in a called Flow, apply these flags to the check tasks inside that Flow. This lets the called Flow finish and its caller continue into independent downstream jobs, while the overall run still fails for the check. Do not set these flags on the `run-flow` caller unless the source CI also continues after that whole stage fails. When installation itself builds (for example through npm's `prepare` lifecycle), keep it as one install task at the default; do not add a separate build task or use `--ignore-scripts`, and note the nested build in the labeling comment task's `properties.description`.
- A Flowbook is a YAML mapping with `flows`; each Flow has `id`, `name`, and ordered `tasks`. A task has `id`, `type`, and task-specific `properties`. Child tasks use `children` where the task schema permits it. The schema lists all legal keys and required values.
- Put every task setting under its `properties` mapping, including common settings such as `environment`, `timeout-seconds`, `stop-on-failure`, and `artifacts`. Use `captured-output-variable` to capture process output; reserve `output-variable` for a task-specific result such as a temporary directory or parsed data value. See [Flowbook format](format.md#task-properties).
- When a command depends on a machine-specific tool name or path (for example `python3` versus `python`, or a compiler path), define a Flow variable such as `Python: $settings{tools.python3:-python3}` with the upstream name as the default, then use `${Python}` in commands. Use `tools.<name>` keys for tool names or paths, do not change the upstream default, and put one sentence in the report explaining any local override; see [machine settings](machine-settings.md). On Windows, `python3` may be the Microsoft Store alias (exit 9009); keep the upstream default, set `tools.python3` or `tools.python` locally, and report 9009 as a platform gap.
- Store direct test-runner JUnit output under `.shunter/` (for example `.shunter/junit/tests.xml`) and run locally with `--html-log .shunter/report.html`, as the Action does. Ensure the destination directory exists or the tool creates it. Before finishing, remove run outputs you created or list anything retained in the report; never commit run outputs and do not add project `.gitignore` entries unless asked.
- Set flow-level `working-directory: ${FlowbookDir}` on every Flow so execution is anchored to the Flowbook location, regardless of the caller's current directory. Keep task-level working directories only for steps that really run elsewhere, such as inside a build directory.
- Prefer Flows by build variant, CI job kind, or standalone stage; use a short main Flow to call them with `run-flow`. Keep each Flow below about 150 lines and at no more than two top-level `if` blocks; split it by variant or stage when it grows beyond that.
- In each task list, put a blank comment spacer immediately before every label comment after the first. Do not start or end a task list with a spacer, put two spacers together, or give a spacer a `name`. For `if`/`else-if`/`else`, put one label above `if` for the full chain; keep chain members adjacent and label each branch's executable children normally.
## Minimal example for every task type

Each fenced `flowbook` block below is a standalone, minimal document checked against the canonical schema and `shunt validate`. Values such as paths and commands are placeholders; replace them with project-specific values before running.

### `comment`

```flowbook
flows:
- id: main
  name: Example
  tasks:
  - id: example
    type: comment
```

### `run-command`

```flowbook
flows:
- id: main
  name: Example
  tasks:
  - id: example
    type: run-command
    properties:
      command: example
```

### `create-directory`

```flowbook
flows:
- id: main
  name: Example
  tasks:
  - id: example
    type: create-directory
    properties:
      directory: example
```

### `check-file-directory`

```flowbook
flows:
- id: main
  name: Example
  tasks:
  - id: example
    type: check-file-directory
    properties:
      path: example
      kind: Any
      expectation: Exists
```

### `delete-directory`

```flowbook
flows:
- id: main
  name: Example
  tasks:
  - id: example
    type: delete-directory
    properties:
      directory: example
```

### `create-text-file`

```flowbook
flows:
- id: main
  name: Example
  tasks:
  - id: example
    type: create-text-file
    properties:
      file-path: example
```

### `run-python`

```flowbook
flows:
- id: main
  name: Example
  tasks:
  - id: example
    type: run-python
    properties:
      run-python-script: true
      path-to-python-script: example
      run-inline-python-script: true
      inline-python-script: example
```

### `set-variable`

```flowbook
flows:
- id: main
  name: Example
  tasks:
  - id: example
    type: set-variable
    properties:
      variable-name: example
```

With `source: TaskOutput`, `set-variable` reads the selected prior task's logged output (combined stdout and stderr when logging is enabled), not its `output-variable`. An empty `source-task` means the previous executed task in the same flow, call and iteration. A non-empty `regex` selects `regex-group` (default 1); if it does not match, the task fails. Use a producer's `captured-output-variable` followed by `extract-text` when you need captured process output regardless of logging, or need `extract-text` options such as `match-index`, multiline or case-insensitive matching.

### `construct-path`

```flowbook
flows:
- id: main
  name: Example
  tasks:
  - id: example
    type: construct-path
    properties:
      input-var: example
      output-var: example
```

### `get-path-component`

```flowbook
flows:
- id: main
  name: Example
  tasks:
  - id: example
    type: get-path-component
    properties:
      input-var: example
      output-var: example
      component: Drive
```

### `if`

The `condition` is a Python expression. It is evaluated for truth, and Flow variables are available in the `variables` dictionary by name. For example, `variables.get("RunTests") == "true"` reads the `RunTests` Flow variable. The expression also receives `env` (the process environment mapping), `task` and `workflow` namespaces, the `flow` API object, and Python built-ins. Use quoted strings for Flow variable values.

```flowbook
variables:
- name: RunTests
  value: "true"
flows:
- id: main
  name: Example
  tasks:
  - id: example
    type: if
    properties:
      condition: 'variables.get("RunTests") == "true"'
    children:
    - id: enabled
      type: run-command
      properties:
        command: echo tests-enabled
```

### `else`

```flowbook
flows:
- id: main
  name: Example
  tasks:
  - id: prior-if
    type: if
    properties:
      condition: 'True'
  - id: example
    type: else
```

### `else-if`

```flowbook
flows:
- id: main
  name: Example
  tasks:
  - id: prior-if
    type: if
    properties:
      condition: 'True'
  - id: example
    type: else-if
    properties:
      condition: example
```

### `copy-files`

```flowbook
flows:
- id: main
  name: Example
  tasks:
  - id: example
    type: copy-files
    properties:
      from-path: example
      to-path: example
```

### `try`

```flowbook
flows:
- id: main
  name: Example
  tasks:
  - id: example
    type: try
```

### `catch`

```flowbook
flows:
- id: main
  name: Example
  tasks:
  - id: prior-try
    type: try
  - id: example
    type: catch
```

### `finally`

```flowbook
flows:
- id: main
  name: Example
  tasks:
  - id: prior-try
    type: try
  - id: prior-catch
    type: catch
  - id: example
    type: finally
```

### `git-command`

```flowbook
flows:
- id: main
  name: Example
  tasks:
  - id: example
    type: git-command
    properties:
      operation: Clone
      local-repo: example
      remote-repo: example
```

### `run-powershell`

```flowbook
flows:
- id: main
  name: Example
  tasks:
  - id: example
    type: run-powershell
    properties:
      run-powershell-script: true
      path-to-powershell-script: scripts/build.ps1
      run-inline-powershell-script: false
```

The file form sets `run-powershell-script: true` and provides `path-to-powershell-script`; it does not need `inline-powershell-script`. For inline code, use `run-powershell-script: false`, `run-inline-powershell-script: true`, and provide the script text:

```yaml
properties:
  run-powershell-script: false
  run-inline-powershell-script: true
  inline-powershell-script: Write-Output 'hello'
```

### `fail`

```flowbook
flows:
- id: main
  name: Example
  tasks:
  - id: example
    type: fail
```

### `export-log`

```flowbook
flows:
- id: main
  name: Example
  tasks:
  - id: example
    type: export-log
    properties:
      export-log-format: HTML
```

### `run-flow`

```flowbook
flows:
- id: main
  name: Example
  tasks:
  - id: example
    type: run-flow
    properties:
      flow: target
- id: target
  name: Target
  tasks: []
```

A called Flow's task-level `fail-run-on-failure: true` with `stop-on-failure: false` records a continued check failure on the overall run while letting its stage continue; the `run-flow` task completes and its caller continues. A called task that fails with the default `stop-on-failure: true` makes `run-flow` fail; set continuation flags on that `run-flow` only if the caller should continue after that stage failure. Omitted `stop-on-failure` defaults to `true`, `fail-run-on-failure` to `false`, and `create-parent-directories` to `true`. Called Flows inherit Flow variables, but resolve their own Flow environment from the process environment; the caller task environment is not inherited. The called Flow's `working-directory` applies while it runs.

### `fail-if`

```flowbook
flows:
- id: main
  name: Example
  tasks:
  - id: example
    type: fail-if
    properties:
      mode: Python
      condition: example
```

### `group`

```flowbook
flows:
- id: main
  name: Example
  tasks:
  - id: example
    type: group
```

### `delete-files`

```flowbook
flows:
- id: main
  name: Example
  tasks:
  - id: example
    type: delete-files
    properties:
      pattern: example
```

### `read-data-value`

```flowbook
flows:
- id: main
  name: Example
  tasks:
  - id: example
    type: read-data-value
    properties:
      file-path: example
      output-variable: example
```

### `write-data-value`

```flowbook
flows:
- id: main
  name: Example
  tasks:
  - id: example
    type: write-data-value
    properties:
      file-path: example
```

### `create-archive`

```flowbook
flows:
- id: main
  name: Example
  tasks:
  - id: example
    type: create-archive
    properties:
      source: example
      destination: example
```

### `extract-archive`

```flowbook
flows:
- id: main
  name: Example
  tasks:
  - id: example
    type: extract-archive
    properties:
      archive-path: example
      destination: example
```

### `download-file`

```flowbook
flows:
- id: main
  name: Example
  tasks:
  - id: example
    type: download-file
    properties:
      url: example
      destination: example
```

### `publish-artifact`

```flowbook
flows:
- id: main
  name: Example
  tasks:
  - id: example
    type: publish-artifact
    properties:
      name: example
      source: example
```

### `for-each`

```flowbook
flows:
- id: main
  name: Example
  tasks:
  - id: example
    type: for-each
    properties:
      items-source: Variable
      pattern: example
      items-variable: example
      item-variable: example
```

### `parallel`

```flowbook
flows:
- id: main
  name: Example
  tasks:
  - id: example
    type: parallel
```

### `calculate-file-hash`

```flowbook
flows:
- id: main
  name: Example
  tasks:
  - id: example
    type: calculate-file-hash
    properties:
      file-path: example
      output-variable: example
```

### `write-checksums`

```flowbook
flows:
- id: main
  name: Example
  tasks:
  - id: example
    type: write-checksums
    properties:
      pattern: example
      destination: example
```

### `verify-checksums`

```flowbook
flows:
- id: main
  name: Example
  tasks:
  - id: example
    type: verify-checksums
    properties:
      checksum-file: example
```

### `create-directory-manifest`

```flowbook
flows:
- id: main
  name: Example
  tasks:
  - id: example
    type: create-directory-manifest
    properties:
      source-directory: example
      manifest-file: example
```

### `verify-directory-manifest`

```flowbook
flows:
- id: main
  name: Example
  tasks:
  - id: example
    type: verify-directory-manifest
    properties:
      source-directory: example
      manifest-file: example
```

### `compare-directories`

```flowbook
flows:
- id: main
  name: Example
  tasks:
  - id: example
    type: compare-directories
    properties:
      left-directory: example
      right-directory: example
```

### `read-repository-state`

```flowbook
flows:
- id: main
  name: Example
  tasks:
  - id: example
    type: read-repository-state
    properties:
      repository-directory: example
      output-variable: example
```

### `check-process-startup`

```flowbook
flows:
- id: main
  name: Example
  tasks:
  - id: example
    type: check-process-startup
    properties:
      executable: example
      observation-seconds: 1
```

### `read-file-metadata`

```flowbook
flows:
- id: main
  name: Example
  tasks:
  - id: example
    type: read-file-metadata
    properties:
      file-path: example
      output-variable: example
```

### `read-test-report`

```flowbook
flows:
- id: main
  name: Example
  tasks:
  - id: example
    type: read-test-report
    properties:
      file-path: example
      output-variable: example
```

### `extract-text`

```flowbook
flows:
- id: main
  name: Example
  tasks:
  - id: example
    type: extract-text
    properties:
      pattern: example
      output-variable: example
```

`extract-text` accepts text directly or from a file and fails if the pattern or selected capture does not match. To extract captured output from a prior command, set `captured-output-variable` on that command and pass the variable as `text` to this task.

### `validate-data`

```flowbook
flows:
- id: main
  name: Example
  tasks:
  - id: example
    type: validate-data
    properties:
      data-file: example
      schema-file: example
```

### `compare-data`

```flowbook
flows:
- id: main
  name: Example
  tasks:
  - id: example
    type: compare-data
    properties:
      left-file: example
      right-file: example
```

### `temporary-directory`

```flowbook
flows:
- id: main
  name: Example
  tasks:
  - id: example
    type: temporary-directory
    properties:
      output-variable: example
```

### `sleep`

```flowbook
flows:
- id: main
  name: Example
  tasks:
  - id: example
    type: sleep
    properties:
      duration-milliseconds: 1000
```

## Flowbook style for CI migrations

Set flow-level `working-directory: ${FlowbookDir}` on every Flow. A task-level working directory overrides that default and should appear only when the step really runs elsewhere, such as inside a build directory; relative task-level values resolve under the Flow default.

Shunter assigns a generated task name when `name` is omitted. The name is based on the task type and the task's identifying properties, such as a command or path, so keep it where possible. Use exactly one nonblank `comment` task immediately above each task it labels; its `name` must exactly match `properties.comment`. Comment text says what the step does, not where it was migrated from, and does not repeat the command shown by the task. Put provenance, rationale, flags and other extra context in that comment task's `properties.description`. Put a Flow overview in the Flow's `description`, not in another comment above the first task's label. Use a blank `comment` task only as a visual spacer between logical steps or groups. In every task list, place one spacer immediately before each label comment after the first; never put one at the top or end, double them, or give one a `name`. A spacer has no `name` and `properties.comment: ''. For an `if`/`else-if`/`else` chain, one label comment with the usual spacer rule sits immediately above `if` and labels the whole chain; `else-if` and `else` follow the previous member directly and have no comment above them. Each branch child list uses the normal label rules, with no spacer before its first label. Comments are presentational: put executable behavior in task properties and preserve the upstream command semantics.

A spacer is a `comment` task with no `name` and `properties.comment: ''`. By default, keep one `<project>.flowbook` at the repository root, as the gallery examples do; follow an existing CI folder convention when the project already has one, and make the wrapper's `file:` path match the Flowbook's location.

This short example keeps generated names for both commands, gives the configure step a flow-level overview in its description, labels each task with one immediately preceding comment, places a spacer before the second label, and puts extra context in that comment task's `description`. In a conditional chain, put the label above `if` only; child tasks have their own labels:

```yaml
flows:
- id: main
  name: Main
  tasks:
  - id: label-platform
    type: comment
    name: Select platform
    properties:
      comment: Select platform
  - id: platform
    type: if
    properties:
      condition: variables.get("Os") == "windows"
    children:
    - id: label-windows
      type: comment
      name: Run Windows build
      properties:
        comment: Run Windows build
    - id: windows
      type: run-flow
      properties:
        flow: windows-build
  - id: else-if
    type: else-if
    properties:
      condition: variables.get("Os") == "linux"
    children:
    - id: label-linux
      type: comment
      name: Run Linux build
      properties:
        comment: Run Linux build
    - id: linux
      type: run-flow
      properties:
        flow: linux-build
  - id: else
    type: else
    children:
    - id: label-other
      type: comment
      name: Run other build
      properties:
        comment: Run other build
    - id: other
      type: run-flow
      properties:
        flow: other-build
```

```flowbook-style
flows:
- id: ci
  name: CI
  description: Configure and build the project for local CI checks.
  working-directory: ${FlowbookDir}
  tasks:
  - id: configure-label
    name: Configure project
    type: comment
    description: This step keeps the configure action used by the upstream workflow.
    properties:
      comment: Configure project
  - id: configure
    type: run-command
    properties:
      command: echo configure
  - id: group-spacer
    type: comment
    properties:
      comment: ''
  - id: build-label
    name: Build project
    type: comment
    description: This step enables the optional release flags used by CI.
    properties:
      comment: Build project
  - id: build
    type: run-command
    properties:
      command: echo build
```

## CI concept mapping

| CI concept | Flowbook or wrapper | Limits and migration action |
| --- | --- | --- |
| Jobs | Flows by build variant, job kind, or standalone stage | Use a short main Flow to call stages with `run-flow`; one wrapper remains the default. |
| Steps | Tasks | Use `run-command` for existing scripts and commands. |
| Chained checks and tests | Separate check tasks followed by the test task | Call the underlying tools directly and flag each check task so all failures are reported while the run fails; keep JUnit on the test task. Keep tox/nox isolation with one task per environment. |
| Matrix | Wrapper matrix; pass a Flow variable only when the Flow reads it | For large matrices, keep the Flowbook compact: matrix cells stay in the wrapper, pass only values read by commands, do not duplicate tasks per cell, and use the existing condition mechanism on one task for conditional steps across OSes. OS-only setup and services that cannot be represented portably stay in the wrapper and are listed as gaps. |
| Environment | Flow/task `environment`; `--var` for Flowbook values | Provider environment and secret injection stay in CI. |
| Secrets | CI secret store, injected environment | Never copy secret values into a Flowbook or report. |
| Caches | CI cache action/plugin | No portable cache equivalent; keep cache management in the wrapper. |
| Artifacts | Task `artifacts`; `publish-artifact`; provider upload | Provider retention and cross-job transfer remain provider-specific. |
| Conditions | `if`, `else-if`, `else`, `fail-if`, enabled/conditions where supported | Provider event/permission conditions remain in CI. |
| Services/containers | Existing container command via `run-command`, if locally available | No general service orchestration equivalent; keep setup and lifecycle in CI or project scripts. |
| Triggers | CI wrapper | Flowbooks do not schedule runs. |
| Reusable workflows | `run-flow` for shared Flowbook logic | Provider reusable workflow inputs/permissions remain in CI. |

Map CI jobs to Flows by build variant, job kind, or standalone stage. Put shared setup in a Flow that others call; keep a short main Flow that calls stages in order with `run-flow`. For matrices, cells can call a variant Flow directly with `--flow`, or pass `Job`/`Os` to one dispatch chain whose branches contain only `run-flow` tasks and their label comments. Do not put inline work under a dispatching `if`; keep small option changes inside a variant Flow. Keep wrapper matrices, avoid task duplication per matrix cell, and leave non-portable OS setup and services in the wrapper as documented gaps. Prefer one wrapper workflow. Give every additional Flow or wrapper a one-line report justification such as a distinct trigger or publish/deploy side effect. Keep each Flow below about 150 lines and at no more than two top-level `if` blocks; split by variant or stage. When migrating, mirror the source workflow runners, matrix, action versions, and triggers; sample values are placeholders for new setups. Do not commit run outputs such as `.shunter/` or JUnit files such as `report.xml`, and do not add `.gitignore` entries unless asked.

If `npm test` (or another package script) only runs the test runner, append JUnit flags after `npm test --`. If it chains checks and tests, split the checks and tests into separate tasks and call underlying tools directly. For tox or nox, use one task per environment and keep the tool's isolated environment; flag check environments with `stop-on-failure: false` and `fail-run-on-failure: true`. Keep JUnit only on the test task. Shunter reports every failure in one run, while a chained script stops at the first; the split is allowed and does not change upstream semantics. Explain it in the comment task's `properties.description`. A missing required JUnit file does not add a second artifact error after the task command has failed.

## Validate and run until green

1. Run `shunt validate path/to/build.flowbook`. For a selected flow, add `--flow <id-or-name>`. Use `--format json` to consume stable issue fields (`severity`, `file`, `line`, `column`, `path`, `code`, `message`, `hint`). Human output is the default; apply its fix hints and validate again.
2. Run the same Flow locally: `shunt run path/to/build.flowbook --ci none` (or `shunt path/to/build.flowbook --ci none`). Use the same tool versions and inputs as CI.
3. Read the generated HTML report and its JSON sidecar. In JSON, inspect the top-level `runStatus` and `errorMessage`, then each task's `status`, `failureMessage`, and `attempts` entries (`exitCode` and `message`). Compare JSON `testResults` with the number of `<testcase>` elements in the JUnit file written by the command; they must match, and zero is a defect. Then compare with the runner's own total. A difference is acceptable only when the runner's reporting shape explains it (for example, Node writes parent tests with subtests as `<testsuite>` elements); record that explanation in the report. Find the first failed task in execution order; it usually explains downstream skips. Fix the cause and repeat validation and run until green. If a task fails for a reason outside the Flowbook, run the project's own CI command (for example `npm test`) on the same machine. If it fails the same way, report an upstream or platform failure with quoted output, keep the Flowbook unchanged, do not edit project files or skip the task, and confirm every other task still ran. Otherwise, fix the Flowbook defect.
4. Compare tests, artifacts, exit behavior, and failure paths with the original CI. Report every mapping, gap, and assumption.

A `run-flow` task with `properties.flowbook` naming another Flowbook resolves relative to the calling Flowbook. The called Flow is selected by `properties.flow`. Do not put `${RepoRoot}` in that path: it is not expanded.

For multiline commands, Shunter runs every line and returns the last line's status. Prefer one task per command; if a sequence must stay together, use `command1 || exit /b 1` on each Windows `cmd` line or chain with `&&`. On Linux use `set -e` for `/bin/sh`, or invoke Bash explicitly with `bash -eo pipefail` when pipeline failures must count.

## Common mistakes

- Put every task setting under `properties`, including common settings such as
  `environment`, `timeout-seconds`, `stop-on-failure`, and `artifacts`.
  Use `captured-output-variable` to capture process output. Use
  `output-variable` for a task-specific result such as a temporary directory.

| Wrong | Right |
| --- | --- |
| Put common settings beside the task's `properties` map. | Put all task settings, including common settings, inside `properties`; use `captured-output-variable` for process output and `output-variable` for a task-specific result. |
| Leave a plain YAML scalar containing `: ` or starting with a YAML indicator. | Quote string values such as `"Total Tests: 2"` so YAML keeps them as strings. |
| Copy PowerShell syntax from a GitHub Windows step into `run-command`. | GitHub Windows jobs default to `pwsh`, while Shunter `run-command` uses `cmd.exe`; use `run-powershell` for PowerShell syntax (`pwsh` by default, or `powershell.exe` with Windows PowerShell 5.1), or translate it to cmd. |
| Expect `${...}` to expand inside inline Python or PowerShell, or need literal shell `${...}` syntax. | Inline script bodies pass through verbatim; pass values through task `environment` (`os.environ["NAME"]` or `$env:NAME`). In command text, write `$${` for a literal `${` (`$${name}` becomes `${name}`). `$$${A}` stays `$${A}`; only `${` is escapable, so `$$env{NAME}` and `$$settings{key}` still expand after the leading `$`. |
| Keep independent checks chained with tests in one task. | Split them into direct tool calls, or keep tox/nox environments isolated with one task per environment; flag check tasks and attach JUnit only to the test task. |
| `properties: {flowbook: '${RepoRoot}/ci/build.flowbook'}` | `properties: {flowbook: 'ci/build.flowbook'}` (relative to caller). |
| Export empty `CC`/`CXX` variables on every platform/job. | Set toolchain variables only for jobs that need them; otherwise inherit the runner environment. |
| Capture a source commit with a regex that has no capture group. | Use a capturing group and validate the captured value on a real log line. |
| Read `TaskOutput` as an output variable. | It reads the selected prior task's combined logged output (stdout and stderr when logging is enabled). To extract captured process output, set `captured-output-variable` on the producing task and pass `${Variable}` to `extract-text`. A regex no-match fails `set-variable`. |
| Publish JUnit even when no test command ran or the file is empty. | When the upstream test runner can emit JUnit (for example pytest `--junitxml`, jest-junit, or ctest `--output-junit`), add that flag to the test task only and attach its produced file. This is the one allowed change to an upstream command; note it in the labeling comment task's `properties.description`. Never attach a file the command does not produce. |

For pytest under `tox -e tests`, use `tox -e tests -- --junitxml="${FlowbookDir}/.shunter/junit/tests.xml"` when `tox.ini` passes `{posargs}`. Otherwise, tox 4 can set `PYTEST_ADDOPTS` with `tox -e tests -x "testenv:tests.set_env+=PYTEST_ADDOPTS=--junitxml=${FlowbookDir}/.shunter/junit/tests.xml"`. A task-level `PYTEST_ADDOPTS` does not reach pytest unless tox lists it in `passenv`. CTest resolves relative JUnit paths against its build/test directory, so use an absolute Flowbook-based path and point the artifact to the same file. The tox form was verified in the Loguru migration; other tox configurations remain unverified. On Windows, avoid inserting `${FlowbookDir}` directly in tox `-x` overrides because its backslashes can be parsed as escapes; when tox runs from the project root, use a project-relative `--junitxml=.shunter/junit/tests.xml` path instead. The Loguru migration verified this relative-path workaround.

Follow [the first CI report walkthrough](ci.md#from-flowbook-to-your-first-ci-report). Use the documented [CI migration guidance](migrate-ci.md) and [provider wrapper examples](ci.md). Check the original CI's actual commands before adopting examples. For release pipelines, preserve signing, packaging, versioning, and publication steps explicitly, then verify each output before changing required checks.

## Migration prompt

Copy [the agent-neutral migration prompt](agent-migration-prompt.md) into your coding agent. It includes inventory, preservation, validation, mapping, safety, and a small-context variant.
