# Migrate an existing CI build to Shunter

Give your coding agent the existing workflow, the repository, and a recent CI run to compare against. The agent moves build commands into a Flowbook you can run locally and in CI. The provider still schedules jobs, sets up the runner, manages credentials, and publishes anything that depends on its APIs.

Install `shunt` and try a local run first if you are new to Shunter. [Quick start](quick-start.md).

## Instructions for a coding agent

For an agent-neutral, copy-paste task prompt, use [the migration prompt](agent-migration-prompt.md). First give the agent the self-contained [guide for AI agents](for-agents.md), which links the format, task, schema, validation and reporting contracts.

Copy this prompt into your agent and fill in the workflow path and baseline run.

> Migrate the build and test pipeline in `<workflow path>` to Shunter. Use `<commit or CI run URL>` as the baseline. Read the workflow, any scripts or reusable jobs it calls, and the project's build documentation. Identify what happens on success, failure, and each supported platform. Then add a Flowbook and a CI wrapper that can run beside the existing pipeline. Use the checked-in project scripts where they already express the build. Show how to validate and run the Flowbook locally. In your report, map every original job or step to its new location or explain why it is still in the original pipeline. Record the tests, artifacts, and failure paths you verified. Mark behavior you could not verify and name any decisions needed before switching the required CI checks.

Pick the closest [migration gallery example](migration-examples/README.md) and copy its structure and style. Follow [the first CI report walkthrough](ci.md#from-flowbook-to-your-first-ci-report); keep the generated wrapper alongside the original CI.

Use this order to carry out the migration.

1. **Record the baseline.** Record the commit, runner image or agent label, tool versions, matrix entries, and trigger. For each job, capture its commands, working directories, shell, environment, conditions, and outputs. Follow reusable workflows, Jenkins shared libraries, and third-party actions far enough to establish what the build consumes and produces. Record secret names and scopes without recording values.
2. **Decide where each step belongs.** Move portable configure, build, test, and package commands into named Flowbook tasks. Keep triggers, matrices that allocate separate runners, checkout, tool installation, caches, service containers, permissions, and credentials in the provider wrapper where applicable. Keep provider-specific publishing and fingerprints there too. Preserve failure behavior, including which steps run after a failure. If a step has no clear equivalent, keep the original step or flag it in the report.
3. **Run locally.** Use the same tool versions and inputs as one CI job, and run on the same OS family when possible (for example, Linux under WSL for an Ubuntu job). Windows `run-command` uses `ComSpec`, where built-ins such as `del`, `copy`, and `rd` can take precedence over package binaries in `node_modules\.bin`; upstream npm scripts may therefore behave differently. npm also runs package scripts and lifecycle scripts (including `prepare` during `npm install`) through its default `cmd.exe` shell on Windows. A script such as `del distribution && tsc` therefore uses cmd's `del` even outside Shunter, and cmd's `del` can return success when the path is missing. Run on the CI's OS family (for example, use WSL for Ubuntu jobs) and treat Windows-only package-script differences as upstream behavior to report, not change. Multiline `run-command` values execute every line through the platform shell and use the final line's exit status; they do not fail fast. Prefer one task per command. If a sequence must stay together, use `command1 || exit /b 1` on every Windows `cmd` line (or chain with `&&`); on Linux use `set -e` for `/bin/sh`, or invoke Bash explicitly with `bash -eo pipefail` when pipeline failures must count. Waited command tasks have empty stdin, so interactive prompts fail fast. Pass non-interactive flags such as `/q`, `-y`, or `--yes`, or set `CI=true`. If your local OS differs from CI, record that in the report instead of editing upstream scripts. Run `shunt validate`, then `shunt run`, and inspect the resulting HTML report. Check that the expected tests actually ran: compare JSON `testResults` with the number of `<testcase>` elements in the JUnit file written by the command; they must match, and zero is a defect. Then compare with the runner's own total. A difference is acceptable only when the runner's reporting shape explains it (for example, Node writes parent tests with subtests as `<testsuite>` elements); record that explanation in the report. Open the same Flowbook in the desktop app if you want to step through it.
4. **Compare old and new runs.** Run both against the same commit in separate workspaces. Compare matrix coverage, test names and outcomes, package contents, exit status, and logs and artifacts available after a failure. In a disposable branch or checkout, make one test fail and confirm the migrated job fails and still publishes its run report. Update required checks or downstream jobs only after the new job passes the comparison.

Mirror the source workflow's runners, matrix, action versions, and triggers when migrating. Values in Shunter's wrapper examples are placeholders for a new setup; they are not pins to copy over an existing pipeline. Write direct test-runner JUnit output under `.shunter/` (for example `.shunter/junit/tests.xml`) and use `--html-log .shunter/report.html` for local runs, as the Action does. Ensure output directories exist or are created by the tool. Before finishing, remove outputs you created or list anything retained in the report. Never commit `.shunter/` run outputs or JUnit files such as `report.xml`, and do not add project `.gitignore` entries unless asked.

For each row in the migration report, record the original step, its new location, the result you expected, and the evidence you observed. Mark anything you only checked locally or could not run on the provider. The two examples below show what that mapping looks like.

## Flowbook authoring style

Put every task setting inside its `properties` mapping, including common
settings such as `environment`, `stop-on-failure`, `timeout-seconds`, and
`artifacts`. Use `captured-output-variable` for process output capture;
`output-variable` remains a task-specific result property. See the
[Flowbook format](format.md#task-properties) for an example.

Set flow-level `working-directory: ${FlowbookDir}` on every Flow. Task-level directories override the Flow default and belong only on steps that really run elsewhere; relative task-level directories resolve under the Flow default.

Keep Shunter's generated task name wherever possible. Shunter builds that name from the task type and identifying properties such as a command, path, or operation. Use exactly one nonblank `comment` task immediately above the task it labels; set its `name` to the same text as `properties.comment`. Comment text says what the step does and does not repeat its command or mention migration provenance. Put extra context such as origin, rationale, or added flags in that comment task's `properties.description`; put a Flow overview in the Flow's `description`. A blank comment task used as a visual spacer omits `name` and has `properties.comment: ''`. In every task list, put a spacer immediately before each label comment after the first; do not put one at the top or end, double them, or give a spacer a `name`. For an `if`/`else-if`/`else` chain, put one label immediately above `if` for the whole chain; keep `else-if` and `else` adjacent to the previous member without comments. Apply the normal label rules inside each branch's `children` list. Comments remain in the Flowbook and editor but do not appear in run output or task totals; task selectors should name executable tasks. Keep comments presentational and preserve upstream command semantics. By default, keep one `<project>.flowbook` at the repository root, unless the project already has a CI folder convention; make the generated wrapper's `file:` path match. The [agent guide](for-agents.md#flowbook-style-for-ci-migrations) has a validated example.

## Map jobs into Flows

When a command depends on a machine-specific tool name or path (for example `python3` versus `python`, or a compiler path), define a Flow variable such as `Python: $settings{tools.python3:-python3}` with the upstream name as the default, then use `${Python}` in commands. Use `tools.<name>` keys for tool names or paths, do not change the upstream default, and put one sentence in the report explaining any local override; see [machine settings](machine-settings.md).

Set flow-level `working-directory: ${FlowbookDir}` on every Flow so execution starts from the Flowbook directory regardless of where the wrapper starts `shunt`.

Prefer one Flow for each build variant or CI job kind (for example `windows-build`, `ubuntu-build`, `sanitize`, or `analyze`) and each standalone stage (such as `install-dev`, `tests`, `lint`, `docs`, or `coverage`). Put shared setup in a Flow called by the others. Keep a short main Flow that calls its stages in order with `run-flow`; a called stage with continued check failures still completes its `run-flow` task while the overall run is marked failed. A normal stopping failure makes the call fail, so put continuation flags on the calling `run-flow` only if later stages should continue after that failure. Each called Flow applies its own working directory and Flow environment; Flow variables are available to it, but caller task and Flow environment values are not inherited. Omitted `stop-on-failure`, `fail-run-on-failure` and `create-parent-directories` default to `true`, `false` and `true` respectively; one wrapper remains the default. For matrix jobs, cells can call a variant Flow directly with `--flow`, or pass `Job`/`Os` to the main Flow, which dispatches through one `if`/`else-if` chain whose branches contain only `run-flow` tasks and their label comments. Do not put inline task bodies under dispatch branches. Small option differences stay as variables or short conditions inside the variant Flow. Do not duplicate tasks per matrix cell; matrix values used only to select a Flow are not Flow variables. Keep OS-only setup and services in the wrapper and list them as gaps. Give each additional Flow or wrapper a one-line justification in the report, such as a different trigger or publish/deploy side effect. Keep each Flow below about 150 lines and at no more than two top-level `if` blocks; split longer Flows by variant or stage. Matrix values can remain in the wrapper when they only choose a Flow. See the OpenColorIO or Godot gallery example for a large build matrix.

When a CI step or package script chains independent checks with tests (for example `npm test` running `xo && ava`, `tsc && xo && node --test`, or `make check`), split lint, format and typecheck into separate tasks that call the underlying tools directly (`npx xo`, `npx tsc --noEmit`, `npx ava`, `ruff check`). Give each check `stop-on-failure: false` and `fail-run-on-failure: true`; keep install, build and prerequisite tasks at the default so dependent work stops if they fail. Shunter reports every failure in one run, while a chained script stops at the first; this split is allowed and does not change upstream semantics. Record the split in the labeling comment task's `properties.description`. For tox or nox, use one task per environment (`tox -e lint`, `tox -e tests`) and keep each isolated environment; flag check environments, and call tools directly only when CI itself does. Keep the JUnit artifact on the test task only. When installation itself builds (for example through npm's `prepare` lifecycle), keep it as one install task at the default; do not add a separate build task or use `--ignore-scripts`, and note the nested build in the labeling comment task's `properties.description`.

If independent CI jobs run even when a check job fails, preserve that behavior across Flow boundaries: put `stop-on-failure: false` and `fail-run-on-failure: true` on each independent check task inside its called Flow. The called Flow then finishes and its caller can run independent package or test jobs, while the overall Shunter run still records the check failure. Leave prerequisite tasks at their defaults, and do not put continuation flags on the `run-flow` call unless CI continues after failure of the entire called stage.

For a large matrix, use the same compact pattern as the [OpenColorIO](migration-examples/opencolorio/README.md) or [Godot](migration-examples/godot/README.md) gallery sample: matrix cells remain in the wrapper while one Flowbook expresses the portable work. Each cell runs the same main Flow only with variables that its commands read. Validate it with `shunt validate main.flowbook`:

```yaml
variables:
  - group: CI
    values:
      - name: BuildVariant
        value: Debug
flows:
  - id: main
    name: Build and test
    working-directory: ${FlowbookDir}
    tasks:
      - id: build
        type: run-command
        properties:
          command: cmake --build "build/${BuildVariant}"
      - id: tests
        type: run-command
        properties:
          command: ctest --test-dir "build/${BuildVariant}" --output-on-failure
```

Each matrix wrapper invocation passes its build variant to the same Flow with `shunt main.flowbook --flow main --var BuildVariant=<matrix-value>`, because the Flow commands read it. Wrapper setup steps such as `setup-node` or `setup-python` select the toolchain and need no Flow variable. Pass a matrix value only when the Flow itself reads it, such as a tox environment, build configuration or CMake preset. A wrapper can instead select part of the Flow with `--task`, `--from`, `--to`, or `--selection` (use one selector option per invocation).

## Publish test results in the Shunter report

Attach a test-result declaration to the task that runs the tests. Each `artifacts` item accepts exactly these keys: `path` (required glob), `type` (required: `file`, `junit`, `trx`, or `nunit`), `name` (optional display name), `required` (optional boolean, defaults to `true`), and `fail-on-failed-tests` (optional boolean for `junit`, `trx`, or `nunit`, defaults to `true`; invalid on `file`). Unknown keys are rejected. When the upstream test runner can emit JUnit (for example pytest `--junitxml`, jest-junit, or ctest `--output-junit`), add that flag on the test task only and attach the resulting file there. This is the one allowed change to an upstream command; note it in the labeling comment task's `properties.description`. Never attach a file the test command does not produce.

This example creates the output directory, runs CTest once, and publishes its JUnit XML from that same task:

```yaml
      - id: test-results-directory
        type: create-directory
        properties:
          directory: .shunter/junit
      - id: unit-tests
        type: run-command
        properties:
          command: ctest --test-dir build --output-on-failure --output-junit "${FlowbookDir}/.shunter/junit/tests.xml"
        artifacts:
          - path: "${FlowbookDir}/.shunter/junit/tests.xml"
            type: junit
            name: Unit tests
```

CTest resolves relative `--output-junit` paths against its build/test directory, so use the absolute Flowbook-based path above; the artifact points to that same file. Use the project's actual build directory, configuration, test filters, and shell syntax. Shunter parses each matching result file, adds its cases to the run report, and publishes a sanitized JUnit result. Failed or errored test cases fail the task by default; set `fail-on-failed-tests: false` only when the original CI intentionally treats them as non-fatal. If no result files match, the default `required: true` fails the task with a required-artifact error. Set `required: false` only when results may legitimately be absent; the run continues and reports that the optional result was not found. Do not declare synthetic or empty JUnit results when tests did not run. For containerized tests, write the XML into a mounted workspace path so Shunter can collect it after the container exits.

When `npm test` (or another package script) only runs the test runner, append JUnit flags after `npm test --`. When that script chains checks and tests, split those checks and tests into separate tasks and call tools directly as described above; the [Node gallery Flowbook](migration-examples/node/node.flowbook) shows direct `node --check` and `node --test` invocations. For tox or nox, use one task per environment rather than bypassing its isolated environment. Declare JUnit only on the test task. If a task command has already failed, Shunter does not add a second required-artifact error just because the JUnit file is missing.

## GitHub Actions example with TinyXML2

Use TinyXML2 at commit `8224e427b655b83dae5e2298f1e6919523a78737`. The upstream workflow runs a matrix across three operating systems and two CMake versions. Each job builds and tests four library variants, installs them into a shared prefix, and runs consumer tests against that installation. [Pinned upstream workflow](https://github.com/leethomason/tinyxml2/blob/8224e427b655b83dae5e2298f1e6919523a78737/.github/workflows/test.yml).

| Original behavior | Where it goes |
| --- | --- |
| Push, pull request, and manual triggers. Separate jobs per OS and CMake version. | The new GitHub workflow keeps those triggers and the Windows and Linux matrix entries. Keep the original macOS entries running in GitHub Actions. |
| Checkout, MSVC environment on Windows, Ninja and the selected CMake version. | The wrapper sets up the same tools before invoking Shunter. |
| Static and shared libraries in Debug and Release, with a static library suffix on Windows. | Four groups in the Flowbook configure, build, and test separate build directories. The wrapper passes the Windows suffix as a variable. |
| Install all four variants into one prefix and test that consumers can find them. | The Flowbook preserves install order and runs all four consumer checks against the same prefix. |

1. Check out the pinned commit in a fresh clone. Copy the [TinyXML2 Flowbook](migration-examples/tinyxml2/tinyxml2.flowbook) to the root as `tinyxml2.flowbook`. Use Ninja and the CMake version from the matrix entry you want to reproduce.
2. On Linux, with `tree` available, run the commands below. On Windows, use a shell with the MSVC build environment and run the Windows variant. The Flowbook runs CTest from each build directory, which works with the older CMake version in the matrix.

   ```sh
   shunt validate tinyxml2.flowbook
   shunt run tinyxml2.flowbook --ci none
   ```

   ```powershell
   shunt run tinyxml2.flowbook --ci none --var StaticPostfix=_static --var 'ListInstallTree=tree /F'
   ```

3. Copy the [GitHub Actions wrapper](migration-examples/tinyxml2/test-shunter.yml) to `.github/workflows/test-shunter.yml`. In your fork with Actions enabled, set the repository variable `SHUNT_RUNNER_VERSION` to an exact published Shunter runner version and push the two new files. Leave the original workflow in place for the first comparison. The wrapper passes values from its matrix, including the platform-specific install listing command.
4. Compare each Windows and Linux job with its original counterpart. Check all four library test runs, all four consumer test runs, and the contents of `install/`, including the Windows library names. Check that the Shunter report opens from the job summary. After the comparison, you can restrict the original workflow to macOS and switch any required Windows and Linux checks to the new job names.

Run each local comparison in a fresh checkout or workspace so cached CMake settings and old install outputs cannot influence the result. Compare `3.15` and `3.x` separately and record the resolved tool versions.

In local comparisons on Linux with CMake 3.31.6 and on Windows with CMake 4.1.2, both the baseline and Flowbook passed all eight test runs and installed the same file paths. The Windows check used the CMake bundled with Visual Studio. The CMake 3.15 jobs and hosted matrix still need CI runs before cutover.

## Jenkins example with Casino Number Guessing Game

Use the tutorial project at commit `c5fab1400dd515c87c875c3e0f44f4d70af0be0a` and take the completed pipeline from the tutorial’s **Add a final delivery stage** section as the baseline. The tutorial’s Test stage runs the game and its test executable directly. The Deliver stage creates a tarball and asks Jenkins to archive and fingerprint it. [Pinned project](https://github.com/jenkins-docs/casino-number-guessing-game/tree/c5fab1400dd515c87c875c3e0f44f4d70af0be0a) · [Completed Jenkins pipeline](https://www.jenkins.io/doc/tutorials/build-a-cpp-app-with-jenkins/#add-a-final-delivery-stage).

| Original behavior | Where it goes |
| --- | --- |
| Start with a clean build directory, configure with CMake, and compile. | The Flowbook creates a fresh temporary directory for each run and configures the source checkout from there. |
| Run the game as a smoke test and run the separate unit test executable. | Two named Flowbook tasks run the same executables and propagate their exit codes. |
| Package the game as `casino_game.tar.gz` with the member `build/casino_game`. | A Flowbook task creates the same package at the root of the checkout. |
| Archive and fingerprint the package after successful delivery. | A Jenkins stage archives the package after Shunter succeeds. An `always` block separately archives the Shunter report when it exists, including after a failed task. |

1. Copy the [casino Flowbook](migration-examples/casino/casino.flowbook) to the root of the pinned checkout as `casino.flowbook`. Use Linux x64 with CMake, Make, a C++ compiler, `tar`, and a pinned Shunter runner on `PATH`. Run the Flowbook from a terminal, then inspect the package and the HTML report.

   ```sh
   shunt validate casino.flowbook
   shunt run casino.flowbook --ci none
   tar -tzf casino_game.tar.gz
   ```

2. Copy the [Jenkins wrapper](migration-examples/casino/Jenkinsfile.shunter) to the root as `Jenkinsfile.shunter`. Create a second Pipeline job that uses the same source and Linux build environment and set its **Script Path** to `Jenkinsfile.shunter`. Install the same Shunter runner version on the agent and make sure the Jenkins job can find `shunt` on its `PATH`. If your Jenkins controller has mixed agent types, set the wrapper’s agent to your Linux build label.
3. Run the original and migrated jobs on the same commit. Check that both run the smoke test and the unit tests and that Jenkins archives the package under the same name with a fingerprint. The game uses random values, so compare test outcomes and the archive member list. Check that a failed test skips package archiving and that Jenkins still retains the Shunter report for that run.

In a local Linux comparison, both builds passed and produced a tarball containing `build/casino_game`. Forcing the Flowbook’s unit test step to fail returned exit code 1, skipped packaging, and produced an HTML report. Verify Jenkins’s archive and fingerprint in your Pipeline job.

See [Running in CI](ci.md) for runner setup and reporting, and [CLI reference](cli.md) for local runs and variable overrides.


When CI runs pytest through `tox -e tests`, keep tox isolation. If `tox.ini` passes `{posargs}`, use `tox -e tests -- --junitxml="${FlowbookDir}/.shunter/junit/tests.xml"`. Otherwise, tox 4 can set `PYTEST_ADDOPTS` for that environment with `tox -e tests -x "testenv:tests.set_env+=PYTEST_ADDOPTS=--junitxml=${FlowbookDir}/.shunter/junit/tests.xml"`. A task-level `PYTEST_ADDOPTS` does not reach pytest unless tox lists it in `passenv`. CTest resolves `--output-junit` relative to its build/test directory, so use an absolute Flowbook-based path; keep the task artifact path pointed at the same file. The tox form was verified in the Loguru migration; other tox configurations remain unverified. On Windows, avoid inserting `${FlowbookDir}` directly in tox `-x` overrides because its backslashes can be parsed as escapes; when tox runs from the project root, use a project-relative `--junitxml=.shunter/junit/tests.xml` path instead. The Loguru migration verified this relative-path workaround.
