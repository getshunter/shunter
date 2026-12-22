# Shunter guide for AI agents

Use this page as the entry point when authoring or migrating Flowbooks. The schema is authoritative; do not guess keys. Use `<path-to-shunt> schema` to print the schema from your downloaded runner, or read the [published Flowbook schema](../schema/flowbook.schema.json). See [machine settings](machine-settings.md) for machine-specific tools. Invoke the runner using the path where you installed or downloaded it; it need not be on `PATH`.

## Authoring checklist

### Core contract
- Read [Flowbook format](format.md), the [task reference](tasks.md), [known limitations](known-limitations.md), and the [CLI reference](cli.md). Pick the closest [migration gallery example](migration-examples/README.md), copy its structure and style, and keep its wrapper beside the original CI configuration.
- A Flowbook is a YAML mapping with `flows`; each Flow has `id`, `name`, and ordered `tasks`. Each task has `id`, `type`, and `properties` (plus `children` where permitted by the schema).
- Put every task setting under its `properties` mapping, including common settings (`environment`, `timeout-seconds`, `on-failure`, `artifacts`). Use `captured-output-variable` for process output capture (it trims leading/trailing whitespace automatically, so prefer it over a separate `set-variable` with `source: TaskOutput`) and `output-variable` for task-specific results such as a temporary directory or parsed data value. Declare `mutable: true` on every Flowbook variable that is assigned at runtime (`set-variable`, `captured-output-variable`, or `output-variable`); variables overridden only via `--var` or `run-flow` `variables:` stay immutable by default. See [Flowbook format](format.md#task-properties).
- Set flow-level `working-directory: ${FlowbookDir}` on every Flow so execution is anchored to the Flowbook location. Keep task-level working directories only for steps that really run elsewhere. Use built-in `${CurrentPlatform}` (`Windows`, `Linux`, etc.) and `${CurrentArchitecture}` in cross-platform conditions and paths instead of shelling out to `uname -m` or duplicating OS variables.

### Flow structure & checks
- Organize Flows by build variant, CI job kind, or standalone stage, and use a short main Flow to call them with `run-flow`. Keep each Flow under ~150 lines and at most two top-level `if` blocks.
- **Prefer granular native tasks over monolithic shell or PowerShell scripts:** decompose multi-step CI shell/PowerShell blocks into discrete Shunter tasks so the workflow structure, branches, variable values, and per-step timings are directly visible in the Flow and HTML report (and step-debuggable). Use native tasks wherever they apply (`create-directory`, `delete-directory`, `delete-files`, `copy-files`, `check-file-directory`, `find-tool`, `set-environment`, `load-environment`, `download-file`, `extract-archive`, `create-archive`, `calculate-file-hash`, `verify-checksums`, `extract-text`, `if`/`else-if`/`else`, `fail-if`, `set-variable`, `publish-artifact`) and use one `run-command` per distinct build/tool invocation (`configure`, `build`, `install`, `test`). Prefer `extract-text` over `awk`/`grep`/`cut` pipelines when parsing downloaded files, and invoke underlying cross-platform tools directly when upstream CI calls thin `Makefile` wrappers (such as `make format-check` wrapping `uv run black --check .`). Reserve inline `run-powershell`, `run-python`, or `run-shell-script` blocks (with `source: Inline`) for small, targeted operations that Shunter does not natively support (such as resolving a wildcard VC++ redistributable directory) rather than wrapping an entire stage in one script. Use `run-python` with `python-runtime: External` when a step needs a project or system Python interpreter rather than Shunter's built-in worker.
- Prefer `mode: Compare` over `mode: Python` on `if`, `else-if`, and `fail-if` tasks whenever a single comparison (`Equals`, `NotEquals`, `Empty`, `NotEmpty`, `IsTrue`, `IsFalse`, `Contains`, `Matches`, `Exists`, `NotExists`) suffices. `Compare` avoids Python worker startup and quoting issues with `${...}` values; reserve `mode: Python` for compound boolean expressions, multi-line parsing, or numeric ordering. When using `mode: Python`, read Flow variables via `v.Name` (or `flow.vars.Name`, defaulting to `""` when unset) and use the built-in helpers `is_true(...)`, `is_false(...)`, `exists(path)`, and `has_line(text, line)` instead of `variables.get(...)` boilerplate or `'${Name}'` string interpolation.
- When a CI step or package script chains independent checks and tests, split lint, format, and typecheck into separate tasks calling the tools directly (`npx xo`, `npx tsc --noEmit`, `npx ava`, `ruff check`):
  - Set `on-failure: ContinueAndFail` on each check task so Shunter reports every failure in one run while still failing the run.
  - Prefer sequential tasks with `on-failure: ContinueAndFail` over `parallel` unless concurrency delivers a substantial wall-time speedup; sequential Flows are simpler to read, reason about, and step-debug (breakpoints inside `parallel` children are ignored).
  - Keep install, build, and prerequisite steps at the default `on-failure: Stop` behavior.
  - For `tox` or `nox` matrices, use one task per environment (`tox -e lint`, `tox -e tests`) and flag check environments; call underlying tools directly only when CI itself does.
  - When checks live in a called Flow, apply continuation flags to the check tasks inside that Flow — not on the calling `run-flow` unless source CI continues after that whole stage fails.
  - When installation itself builds (such as npm's `prepare` lifecycle), keep it as one install task at the default without `--ignore-scripts`, and note the nested build in the labeling comment task's `properties.description`.
  - Explain any split in the labeling comment task's `properties.description`.

### Machine settings, outputs & comments
- For machine-specific tool names or paths, keep the executable name used by upstream CI as the default. For example, for `python -m unittest`, define `Python: $settings{tools.python:-python}` and use `${Python} -m unittest`. For CI-injected environment variables that also need a sensible fallback, use `$env{NAME:-default}` (defaults may contain Windows colons or nested `${Name}` references). On Windows, an executable found on PATH can still be a Microsoft Store alias that exits 9009. Check the default with `python --version` (or the corresponding upstream command) and record any required local override and the settings file used. See [machine settings](machine-settings.md).
- Make Flows idempotent and re-runnable: clean stale output/staging directories inside the repository with `delete-directory` (`delete-tree: true`, `fail-if-directory-doesnt-exist: false`, `allow-delete-unversioned-files-in-repo: true`) and stale files with `delete-files` (`fail-if-no-match: false`). When a repo runs repo-wide formatters or linters (such as `vp check`, `prettier`, or `editorconfig-checker`), clean stale `${FlowbookDir}/.shunter/*` reports in `setup` before checks run so previous local runs do not trigger false lint failures. For external dependency Git clones, branch on `if` (`mode: Compare`, `left: <dir>/.git`, `operator: Exists`) to run `git fetch --tags --force && git clean -fdx` when present and `git clone` in `else`.
- When staging multiple files or globs into one directory, pass newline-separated entries in `copy-files` `from-path` instead of repeating multiple `copy-files` tasks. `parallel` blocks also allow `comment` label and spacer tasks alongside leaf tasks so they follow the same visual style.
- Write direct test-runner JUnit output under `.shunter/` (for example `.shunter/junit/tests.xml`) and run locally with `--html-log .shunter/report.html`. Ensure output directories exist, remove generated outputs before finishing (or list any retained files), never commit run outputs, and do not add `.gitignore` entries unless asked.
- Place a blank comment spacer immediately before every label comment after the first in each task list. Never start or end a list with a spacer, double them, or give a spacer a `name`. For `if`/`else-if`/`else`, put one label above `if` for the whole chain, keep chain members adjacent, and label executable children inside each branch normally.
## Flowbook style for CI migrations

### File location & working directory
- Keep one `<project>.flowbook` at the repository root by default, unless the project already has a CI folder convention; make the wrapper's `file:` path match.
- Set flow-level `working-directory: ${FlowbookDir}` on every Flow. Use task-level working directories only when a step really runs elsewhere (relative task-level values resolve under the Flow default).
- For a Flowbook under `ci/`, a command run from the repository root can use `working-directory: ${FlowbookDir}/..`. Keep report directory creation, the test command's output path, and the artifact glob pointed at the same location. An explicit path such as `${FlowbookDir}/../.shunter/junit/tests.xml` makes the target clear even when tasks have different working directories.

### Generated task names & comment labels
- Omit `name` on executable tasks so Shunter assigns its generated name from the task type and identifying properties.
- Place exactly one nonblank `comment` task immediately above each task it labels, with `name` matching `properties.comment`.
- Write comment text to explain what the step does — do not repeat its command or mention migration provenance. Put provenance, rationale, and added flags in that comment task's `properties.description`, and put a Flow overview in the Flow's `description`.
- Keep comments presentational and preserve upstream command semantics.

### Visual spacers & conditional chains
- A visual spacer is a `comment` task with no `name` and `properties.comment: ''`.
- In every task list, place one spacer immediately before each label comment after the first. Never put a spacer at the top or end of a list, double them, or give a spacer a `name`.
- For an `if`/`else-if`/`else` chain, place one label comment (following the spacer rule) immediately above `if` for the whole chain; keep `else-if` and `else` adjacent to the previous member with no comments above them. Apply normal label and spacer rules inside each branch's `children` list.

This example shows a conditional dispatch chain with labels above `if` and inside each branch:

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
      mode: Compare
      left: ${Os}
      operator: Equals
      right: windows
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
      mode: Compare
      left: ${Os}
      operator: Equals
      right: linux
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
    properties:
      comment: Configure project
      description: This step keeps the configure action used by the upstream workflow.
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
    properties:
      comment: Build project
      description: This step enables the optional release flags used by CI.
  - id: build
    type: run-command
    properties:
      command: echo build
```

## CI concept mapping

| CI concept | Flowbook or wrapper | Limits and migration action |
| --- | --- | --- |
| Jobs | Flows by build variant, job kind, or standalone stage | Use a short main Flow to call stages with `run-flow`; one wrapper remains the default. |
| Steps | Tasks | Decompose multi-step shell/PowerShell blocks into granular native tasks (`download-file`, `extract-archive`, `create-archive`, `copy-files`, `delete-directory`, `check-file-directory`, `if`/`fail-if`, `set-variable`) and single-purpose `run-command` steps; reserve inline scripts for small targeted operations not supported natively by Shunter. |
| Chained checks and tests | Separate check tasks followed by the test task | Call the underlying tools directly and flag each check task so all failures are reported while the run fails; keep JUnit on the test task. Keep tox/nox isolation with one task per environment. |
| Matrix | Wrapper matrix; pass a Flow variable only when the Flow reads it | For large matrices, keep the Flowbook compact: matrix cells stay in the wrapper, pass only values read by commands, do not duplicate tasks per cell, and use the existing condition mechanism on one task for conditional steps across OSes. OS-only setup and services that cannot be represented portably stay in the wrapper and are listed as gaps. |
| Environment | Flow/task `environment`; `--var` for Flowbook values | Provider environment and secret injection stay in CI. |
| Secrets | CI secret store, injected environment | Never copy secret values into a Flowbook or report. |
| Caches | CI cache action/plugin | No portable cache equivalent; keep cache management in the wrapper. |
| Artifacts | Task `artifacts`; `publish-artifact`; provider upload | Prefer attaching multiple `file`/`junit`/`trx`/`nunit` entries (with `required: false` when optional) directly in the producing task's `properties.artifacts` to avoid repetitive tasks. Use standalone `publish-artifact` (with slug-safe names and `required: false` when optional) when you need glob `exclude` patterns, `mode: LocalOnly`, or a separate staging step. Provider retention and cross-job transfer remain provider-specific. |
| Conditions | `if`, `else-if`, `else`, `fail-if`, enabled/conditions where supported | Provider event/permission conditions remain in CI. |
| Services/containers | Existing container command via `run-command`, if locally available | No general service orchestration equivalent; keep setup and lifecycle in CI or project scripts. |
| Triggers | CI wrapper | Flowbooks do not schedule runs. |
| Reusable workflows | `run-flow` for shared Flowbook logic | Provider reusable workflow inputs/permissions remain in CI. |

### Flow organization & matrix rules
- Map CI jobs to Flows by build variant, job kind, or standalone stage, with shared setup in a Flow called by others and a short main Flow calling stages via `run-flow`.
- Put the local entry Flow first and give it `id: main`. Shunt runs the first Flow when `--flow` is omitted. The entry Flow should call the applicable check, build or package, and test stages so a fresh local run produces the artifacts its tests need.
- For matrices, either call a variant Flow directly with `--flow` or pass `Job`/`Os` to one dispatch `if`/`else-if` chain whose branches contain only `run-flow` tasks and their label comments (no inline task bodies).
- Keep wrapper matrices, avoid duplicating tasks per matrix cell, and keep OS-only setup and services in the wrapper as documented gaps.
- Prefer one wrapper workflow and give any additional Flow or wrapper a one-line justification in the report. Keep each Flow below ~150 lines and at most two top-level `if` blocks.
- Mirror the source workflow's runners, matrix, action versions, and triggers; sample values are placeholders for new setups. Never commit `.shunter/` or JUnit outputs, and do not add `.gitignore` entries unless asked.

### Local Development section
When upstream CI assumes CI-provided environment variables, pre-activated toolchains (such as MSVC `VsDevCmd.bat` or pre-installed SDK directories), or runner-only paths, keep the CI Flows faithful to upstream CI and add Flows with `section: Local Development`:
- **Local wrapper Flow(s)** (for example `local-windows` or `dev-build`): verify local prerequisites (`check-file-directory` or `find-tool` with `add-to-path: true` and `search-paths` for user-local directories such as `$env{USERPROFILE}/.local/bin` and `$env{HOME}/.local/bin`), activate toolchains or load `.env` files once via `load-environment` (including `source: VisualStudio` on Windows with `arch: amd64` and an optional `toolset:` pin such as `14.4*`, instead of hand-written `vswhere.exe` PowerShell scripts, or `source: Command`/`DotEnv` for other toolchains), apply local overrides via `set-environment` or `run-flow` `variables`/`environment`, and then call the exact same CI Flow via `run-flow`. For Windows Ninja CMake builds, pass `-DCMAKE_C_COMPILER=cl -DCMAKE_CXX_COMPILER=cl` via `run-flow` `variables:` so CMake does not pick up MinGW/GCC/Clang from `PATH`. When offering an alternate default-generator Flow (`dev-build`), pass separate `BuildDir`/`InstallDir` values (such as `build-local`/`install-local`) via `run-flow` `variables:` so switching generators does not corrupt the CMake cache.
- **Environment check (`check-dev-env`)**: build it from native `load-environment`, `find-tool`, and `check-file-directory` tasks with `on-failure: ContinueAndFail` so every missing tool or dependency is reported in one run. Branch on `${CurrentPlatform}` (`Equals: Windows`), and **run `load-environment` (`source: VisualStudio`) before `find-tool` checks for `cmake`, `ctest`, or `ninja`** because Visual Studio bundles those tools inside its environment rather than on the global `PATH`. Pass the tool's Flow variable (`${CMake}`, `${CTest}`, `${Uv}`) to `find-tool` so machine-settings overrides apply consistently.
- **Opt-in local setup (`install-dev-tools`, `install-windows-deps`)**: install missing tools or stage heavy third-party dependencies under `.shunter/deps` without modifying system directories. Guard each dependency install with `if` (`mode: Compare`, `left: <sentinel-file>`, `operator: NotExists`) so re-runs are idempotent.
- **Scoping:** environment updates from `set-environment`, `load-environment`, `find-tool` (`add-to-path: true`), and `run-flow` `environment:` / `variables:` flow into called Flows and are restored automatically when the Flow returns.
- For self-contained repos where `main` already runs cleanly locally (for example via `uv` or `npm` with `$settings{tools.<name>:-<default>}`), skip the local wrapper Flow (or keep a small `local-build` using `find-tool` `add-to-path: true` if tools live in `~/.local/bin`) and keep `check-dev-env` plus any opt-in tool installer.

### GitHub Actions wrapper conventions
- Grant `contents: read`, `actions: read`, and `checks: write` in the workflow `permissions` so `getshunter/shunter-action@v1` can publish JUnit Check Runs and resolve HTML report URLs.
- For matrix jobs, give each cell a unique `artifact-name` (using a slug, e.g. `<project>-${{ matrix.slug }}.html`) and a distinct `test-report-name` (e.g. `${{ matrix.label }} — Tests`) so matrix cells do not collide.
- Add `id: shunter` on the `shunter-action` step and a follow-up `Shunter HTML report` step (`if: always() && steps.shunter.outputs.report-url != ''`) using a YAML block scalar (`run: |`) so the `: ` colon in the echoed URL message does not break YAML parsing (`shell: bash` on Linux, `shell: pwsh` on Windows).

### Chained checks & test scripts
- When `npm test` (or another package script) only runs the test runner, append JUnit flags after `npm test --`.
- When it chains checks and tests, split checks and tests into separate tasks calling the underlying tools directly, flag check tasks with `on-failure: ContinueAndFail`, and explain the split in the comment task's `properties.description`.
- For `tox` or `nox`, use one task per environment to keep isolation and flag check environments. Attach JUnit only on the test task. A missing required JUnit file does not add a second artifact error after the task command has already failed.

## Validate and run until green

1. **Validate:** run `shunt validate path/to/build.flowbook` (add `--flow <id-or-name>` for a single Flow, or `--format json` for structured `severity`, `file`, `line`, `column`, `path`, `code`, `message`, `hint` fields). Apply fix hints and re-validate.
2. **Run locally:** execute `shunt run path/to/build.flowbook --flow main --ci none --html-log .shunter/report.html` from the repository root in a clean checkout, using the same OS family, tool versions, and inputs as CI when possible (for example, Linux under WSL for an Ubuntu job). Check that a single run reaches the expected test tasks and produces their prerequisites. Record any settings or variable overrides needed to reproduce it.
3. **Inspect reports & test counts:**
   - Read the HTML report and its JSON sidecar (`runStatus`, `errorMessage`, per-task `status`, `failureMessage`, and `attempts`).
   - Compare JSON `testResults` with the number of `<testcase>` elements in the JUnit XML — they must match, and zero is a defect. Then compare against the test runner's own total; differences are acceptable only when explained by the runner's reporting shape (for example, Node writing parent tests with subtests as `<testsuite>` elements) and must be noted in the report.
   - If a task fails for a reason outside the Flowbook, run the project's own CI command (such as `npm test`) on the same machine. If it fails the same way, report the upstream/platform failure with quoted output without editing project files or skipping the task; otherwise fix the Flowbook and repeat until green.
4. **Compare against baseline:** verify tests, artifacts, exit behavior, and failure paths against the original CI and report every mapping, gap, and assumption.

### Shell, Windows `ComSpec`, and stdin rules
- **Relative `run-flow` paths:** `properties.flowbook` resolves relative to the calling Flowbook. Do not put `${RepoRoot}` in that path (it is not expanded).
- **Multiline commands:** Shunter runs every line through the platform shell and returns the last line's exit status (they do not fail fast). Prefer one task per command; if a sequence must stay together, use `command1 || exit /b 1` or `&&` on Windows `cmd`, or `set -e` (`/bin/sh`) / `bash -eo pipefail` on Linux.
- **Linux `run-command` uses `/bin/sh` (`dash` on Ubuntu), not `bash`:** bash-only parameter expansions such as `${i//_/.}` or `${FILE/SQLite/SQLCipher}` fail under `run-command`. Either write POSIX `sh` (`tr`, `sed`) or use `run-shell-script` with `shell: Bash`.
- **Windows `ComSpec` built-ins, `corepack`/`pnpm`, & Git `PATH` shadowing:** `run-command` on Windows uses `ComSpec` (`cmd.exe`), where built-ins such as `del`, `copy`, and `rd` can take precedence over binaries in `node_modules\.bin` (and `cmd`'s `del` can return success when a path is missing). npm also runs package and lifecycle scripts (including `prepare`) through `cmd.exe` on Windows. When a project uses `pnpm` and downstream tools (such as `publint`) invoke bare `pnpm` from `PATH`, run `corepack enable pnpm` (or add `pnpm` to `PATH`) rather than only overriding `--var Pnpm="corepack pnpm"`. On Windows runners with Git Bash, `usr/bin/link.exe` can shadow MSVC `link.exe`; use `load-environment` (`source: VisualStudio`) or `set-environment` (`prepend-path`) to keep MSVC first on `PATH`. Run on the CI's OS family (such as WSL for Ubuntu jobs) and report Windows-only package-script differences as upstream behavior rather than editing project scripts.
- **Empty stdin:** waited command tasks have empty stdin, so interactive prompts fail fast. Pass non-interactive flags (`/q`, `-y`, `--yes`) or set `CI=true`.

## Common mistakes

- Put every task setting under `properties`, including common settings such as `environment`, `timeout-seconds`, `on-failure`, and `artifacts`. Use `captured-output-variable` for process output and `output-variable` for a task-specific result such as a temporary directory.

| Wrong | Right |
| --- | --- |
| Put common settings beside the task's `properties` map. | Put all task settings, including common settings, inside `properties`; use `captured-output-variable` for process output and `output-variable` for a task-specific result. |
| Leave a plain YAML scalar containing `: ` or starting with a YAML indicator. | Quote string values such as `"Total Tests: 2"` so YAML keeps them as strings. |
| Copy PowerShell syntax from a GitHub Windows step into `run-command`. | GitHub Windows jobs default to `pwsh`, while Shunter `run-command` uses `cmd.exe`; use `run-powershell` (`source: Inline` or `File`, defaulting to `powershell-version: Auto`, `error-action-preference: Stop`, `execution-policy: Bypass`, and `non-interactive: true`) for PowerShell syntax, or translate it to `cmd`. |
| Expect `${...}` to expand inside inline Python or PowerShell, or collide with shell `${VAR}` in `run-command`. | Inline Python and PowerShell bodies pass through verbatim (and `run-shell-script` does too unless `expand-variables: true`). Pass Flow values via task `environment` (`os.environ["NAME"]` or `$env:NAME`) or use `(Get-Location).Path` in PowerShell when anchored to `${FlowbookDir}`. In `run-command`, Shunter expands `${NAME}` before the shell sees it: use `$VAR`, `$${VAR}` for literal `${` (`$$${A}` stays `$${A}`; only `${` is escapable), `$env{VAR:-default}` in `environment`, or `captured-output-variable`. |
| Assign a Flow variable at runtime without `mutable: true`. | Declare `mutable: true` on any variable written by `set-variable`, `captured-output-variable`, or `output-variable`. Variables overridden only by `--var` or `run-flow` `variables:` do not need `mutable: true`. |
| Use bashisms (`${i//_/.}`) inside Linux `run-command`. | `run-command` on Linux runs `/bin/sh` (`dash` on Ubuntu). Write POSIX `sh` (`tr`, `sed`) or use `run-shell-script` with `shell: Bash`. |
| Delete an unversioned build/staging directory inside a Git repo without opting in. | Set `allow-delete-unversioned-files-in-repo: true` (plus `delete-tree: true` and `fail-if-directory-doesnt-exist: false`) on `delete-directory` for repo-local outputs like `dist/` or `.shunter/...`. |
| Check `cmake`/`ninja` before loading Visual Studio in Windows `check-dev-env`. | Run `load-environment` (`source: VisualStudio`) *before* `find-tool` checks for tools bundled with Visual Studio, and set `on-failure: ContinueAndFail` on each check. |
| Pass a trailing backslash before a closing quote on Windows (`TARGETDIR="${FlowbookDir}\target\"`). | `\"` escapes the closing quote in Windows command-line parsing; omit the trailing backslash (`TARGETDIR="${FlowbookDir}\target"`). |
| Use a Python `condition` for a simple equality, emptiness, boolean, or path-existence check. | Use `mode: Compare` (`left`, `operator`, `right`) whenever possible; it avoids Python startup and quoting traps with `${...}` values. Reserve `mode: Python` for compound logic, multi-line parsing, or numeric comparisons, and use `v.Name` (or `flow.vars.Name`) with `is_true`, `is_false`, `exists`, and `has_line` rather than `'${Name}'` or `variables.get(...)` boilerplate. |
| Wrap an entire multi-step download/extract/build/package stage inside one multiline `run-command` or `run-powershell` block. | Decompose it into granular native Shunter tasks (`download-file`, `extract-archive`, `copy-files`, `delete-directory`, `check-file-directory`, `create-archive`, `if`/`fail-if`, `set-variable`) plus one `run-command` per distinct tool call; keep inline scripts small and targeted for OS/tool probes Shunter does not cover natively. |
| Keep independent checks chained with tests in one task. | Split them into direct tool calls, or keep tox/nox environments isolated with one task per environment; flag check tasks and attach JUnit only to the test task. |
| `properties: {flowbook: '${RepoRoot}/ci/build.flowbook'}` | `properties: {flowbook: 'ci/build.flowbook'}` (relative to caller). |
| Export empty `CC`/`CXX` variables on every platform/job. | Set toolchain variables only for jobs that need them; otherwise inherit the runner environment. |
| Capture a source commit with a regex that has no capture group. | Use a capturing group and validate the captured value on a real log line. |
| Read `TaskOutput` as an output variable. | It reads the selected prior task's combined logged output (stdout and stderr when logging is enabled). To extract captured process output, set `captured-output-variable` on the producing task and pass `${Variable}` to `extract-text`. A regex no-match fails `set-variable`. |
| Publish JUnit even when no test command ran or the file is empty. | When the upstream test runner can emit JUnit (for example pytest `--junitxml`, jest-junit, or ctest `--output-junit`), add that flag to the test task only and attach its produced file. This is the one allowed change to an upstream command; note it in the labeling comment task's `properties.description`. Never attach a file the command does not produce. |

### Pytest under tox
- When `tox.ini` passes `{posargs}`, use `tox -e tests -- --junitxml="${FlowbookDir}/.shunter/junit/tests.xml"`.
- Otherwise, tox 4 can set `PYTEST_ADDOPTS` with `tox -e tests -x "testenv:tests.set_env+=PYTEST_ADDOPTS=--junitxml=${FlowbookDir}/.shunter/junit/tests.xml"` (a task-level `PYTEST_ADDOPTS` does not reach pytest unless tox lists it in `passenv`).
- On Windows, avoid inserting `${FlowbookDir}` directly in tox `-x` overrides because its backslashes can be parsed as escapes; when tox runs from the project root, use a project-relative `--junitxml=.shunter/junit/tests.xml` path instead.
- For CTest, resolve `--output-junit` with an absolute `${FlowbookDir}` path and point the artifact to that same file. *(The tox forms above were verified in the Loguru migration; other tox configurations remain unverified.)*

### Multi-project `.trx` / NUnit reports & live HTTP smoke tests
- For .NET solutions with multiple test projects or target frameworks, pass `--results-directory "${FlowbookDir}/.shunter/trx" --logger trx` to `dotnet test` and attach `${FlowbookDir}/.shunter/trx/*.trx` with `type: trx` (Shunter parses all matched `.trx` files natively). To consolidate JUnit, TRX, or NUnit files into a single deterministic JUnit XML + JSON summary variable, use `merge-test-reports` (`format: Auto` detects the format from each file's XML root element).
- For cross-platform HTTP server smoke tests without OS-specific process-kill scripts: generate a small server script with `create-text-file` (exposing `/health` and `/shutdown`), launch it inside `try` with `run-command` (`wait-for-completion: false`), poll `/health` with `wait-for-endpoint`, verify the response with `http-request` + `read-data-value` (`source: Text`, `format: Json`) + `fail-if`, and call `POST /shutdown` inside `finally` with `on-failure: ContinueAndIgnore`.

Follow [the first CI report walkthrough](ci.md#from-flowbook-to-your-first-ci-report). Use the documented [CI migration guidance](migrate-ci.md) and [provider wrapper examples](ci.md). Check the original CI's actual commands before adopting examples. For release pipelines, preserve signing, packaging, versioning, and publication steps explicitly, then verify each output before changing required checks.

## Migration prompt

Copy [the agent-neutral migration prompt](agent-migration-prompt.md) into your coding agent. It includes inventory, preservation, validation, mapping, safety, and a small-context variant.

## Minimal example for every task type

Each fenced `flowbook` block below is a standalone, minimal document checked against the canonical schema and `shunt validate`. Values such as paths and commands are placeholders; replace them with project-specific values before running.

<!-- task-examples:start -->
#### `comment`

```flowbook
flows:
- id: main
  name: Example
  tasks:
  - id: example
    type: comment
```

#### `run-command`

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

#### `create-directory`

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

#### `check-file-directory`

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

#### `delete-directory`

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

#### `create-text-file`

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

#### `run-python`

```flowbook
flows:
- id: main
  name: Example
  tasks:
  - id: example
    type: run-python
    properties:
      path-to-python-script: example
      inline-python-script: example
```

#### `set-variable`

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

#### `construct-path`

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

#### `get-path-component`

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

#### `if`

Prefer `mode: Compare` (`left`, `operator`, `right`) whenever a single comparison suffices (`Equals`, `NotEquals`, `Contains`, `NotContains`, `Matches`, `Exists`, `NotExists`, `Empty`, `NotEmpty`, `IsTrue`, `IsFalse`). `Compare` evaluates natively without starting Python and avoids quoting issues with `${...}` expansion. Reserve `mode: Python` (the default when `mode` is omitted) for compound boolean logic, multi-line parsing, or numeric comparisons; in Python mode, read Flow variables via `v.Name` (or `flow.vars.Name`, returning `""` when unset) and use `is_true(value)`, `is_false(value)`, `exists(path)`, and `has_line(text, line)` (also on `flow.*`, alongside `variables`, `env`, `task`, `workflow`, and Python built-ins).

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
      mode: Compare
      left: "${RunTests}"
      operator: IsTrue
    children:
    - id: enabled
      type: run-command
      properties:
        command: echo tests-enabled
```

#### `else`

```flowbook
flows:
- id: main
  name: Example
  tasks:
  - id: prior-if
    type: if
    properties:
      mode: Compare
      left: "true"
      operator: IsTrue
  - id: example
    type: else
```

#### `else-if`

```flowbook
flows:
- id: main
  name: Example
  tasks:
  - id: prior-if
    type: if
    properties:
      mode: Compare
      left: "${Mode}"
      operator: Equals
      right: "fast"
  - id: example
    type: else-if
    properties:
      mode: Compare
      left: "${Mode}"
      operator: Equals
      right: "full"
```

#### `copy-files`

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

#### `try`

```flowbook
flows:
- id: main
  name: Example
  tasks:
  - id: example
    type: try
```

#### `catch`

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

#### `finally`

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

#### `git-command`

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

#### `run-powershell`

```flowbook
flows:
- id: main
  name: Example
  tasks:
  - id: example
    type: run-powershell
    properties:
      source: File
      path-to-powershell-script: scripts/build.ps1
```

The file form sets `source: File` and provides `path-to-powershell-script`; it does not need `inline-powershell-script`. For inline code, use `source: Inline` (the default) and provide `inline-powershell-script`. `powershell-version` defaults to `Auto` (`pwsh`, falling back to `powershell.exe` on Windows), `error-action-preference` defaults to `Stop`, `execution-policy` defaults to `Bypass` on Windows, and `non-interactive` defaults to `true`. `parameters` works for both script files and inline scripts (received via `$args` or `param(...)`), and `working-directory` resolves relative to the Flow working directory:

```yaml
properties:
  source: Inline
  inline-powershell-script: Write-Output 'hello'
```

#### `fail`

```flowbook
flows:
- id: main
  name: Example
  tasks:
  - id: example
    type: fail
```

#### `export-log`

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

#### `run-flow`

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

A called Flow's task-level `on-failure: ContinueAndFail` records a continued check failure on the overall run while letting its stage continue; the `run-flow` task completes and its caller continues. A called task that fails with the default `on-failure: Stop` makes `run-flow` fail; set `on-failure: ContinueAndFail` or `ContinueAndIgnore` on that `run-flow` only if the caller should continue after that stage failure. Omitted `on-failure` defaults to `Stop`, and `create-parent-directories` defaults to `true`. Called Flows inherit Flow variables, scoped `run-flow` `variables`/`environment` overrides, and runtime environment changes from `set-environment`, `load-environment`, or `find-tool` (`add-to-path: true`), all restored on return; the caller's static Flow `environment` block is not inherited. The called Flow's `working-directory` applies while it runs.

#### `fail-if`

```flowbook
flows:
- id: main
  name: Example
  tasks:
  - id: example
    type: fail-if
    properties:
      mode: Compare
      left: "${TargetDir}"
      operator: Empty
      message: "TargetDir must be set."
```

#### `group`

```flowbook
flows:
- id: main
  name: Example
  tasks:
  - id: example
    type: group
```

#### `delete-files`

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

#### `read-data-value`

```flowbook
flows:
- id: main
  name: Example
  tasks:
  - id: example
    type: read-data-value
    properties:
      file-path: example
      text: example
      output-variable: example
```

#### `write-data-value`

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

#### `create-archive`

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

#### `extract-archive`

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

#### `download-file`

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

#### `publish-artifact`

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

#### `for-each`

```flowbook
flows:
- id: main
  name: Example
  tasks:
  - id: example
    type: for-each
    properties:
      pattern: example
      items-variable: example
      range-start: example
      range-end: example
      range-step: example
      file-path: example
      regex-pattern: example
      item-variable: example
      items-source: List
```

#### `while`

```flowbook
flows:
- id: main
  name: Example
  tasks:
  - id: example
    type: while
    properties:
      condition: example
```

#### `repeat-until`

```flowbook
flows:
- id: main
  name: Example
  tasks:
  - id: example
    type: repeat-until
    properties:
      condition: example
```

#### `break`

```flowbook
flows:
- id: main
  name: Example
  tasks:
  - id: loop
    type: for-each
    properties:
      items: "a\nb"
    children:
    - id: example
      type: break
```

#### `continue`

```flowbook
flows:
- id: main
  name: Example
  tasks:
  - id: loop
    type: for-each
    properties:
      items: "a\nb"
    children:
    - id: example
      type: continue
```

#### `parallel`

```flowbook
flows:
- id: main
  name: Example
  tasks:
  - id: example
    type: parallel
```

#### `calculate-file-hash`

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

#### `write-checksums`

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

#### `verify-checksums`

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

#### `create-directory-manifest`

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

#### `verify-directory-manifest`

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

#### `compare-directories`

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

#### `read-repository-state`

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

#### `check-process-startup`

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

#### `read-file-metadata`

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

#### `read-test-report`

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

#### `extract-text`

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

#### `validate-data`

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

#### `compare-data`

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

#### `temporary-directory`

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

#### `sleep`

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

#### `log-message`

```flowbook
flows:
- id: main
  name: Example
  tasks:
  - id: example
    type: log-message
    properties:
      message: example
```

#### `replace-text`

```flowbook
flows:
- id: main
  name: Example
  tasks:
  - id: example
    type: replace-text
    properties:
      file-path: example
      find: example
```

#### `find-tool`

```flowbook
flows:
- id: main
  name: Example
  tasks:
  - id: example
    type: find-tool
    properties:
      tool: example
```

#### `run-shell-script`

```flowbook
flows:
- id: main
  name: Example
  tasks:
  - id: example
    type: run-shell-script
    properties:
      shell-executable: example
      path-to-shell-script: example
      inline-shell-script: example
```

#### `http-request`

```flowbook
flows:
- id: main
  name: Example
  tasks:
  - id: example
    type: http-request
    properties:
      url: example
```

#### `wait-for-endpoint`

```flowbook
flows:
- id: main
  name: Example
  tasks:
  - id: example
    type: wait-for-endpoint
    properties:
      url: example
      host: example
```

#### `merge-test-reports`

```flowbook
flows:
- id: main
  name: Example
  tasks:
  - id: example
    type: merge-test-reports
    properties:
      pattern: example
      destination: example
```

#### `set-environment`

```flowbook
flows:
- id: main
  name: Example
  tasks:
  - id: example
    type: set-environment
```

#### `load-environment`

```flowbook
flows:
- id: main
  name: Example
  tasks:
  - id: example
    type: load-environment
    properties:
      command: example
      file-path: example
```
<!-- task-examples:end -->
