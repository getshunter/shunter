# Migrate an existing CI build to Shunter

Give your coding agent the existing workflow, the repository, and a recent CI run to compare against. The agent moves portable build steps into a Flowbook you can run locally and in CI, while your CI provider keeps scheduling jobs, setting up runners, managing credentials, and publishing provider-specific outputs.

New to Shunter? Install `shunt` and try a local run first in the [Quick start](quick-start.md).

## Instructions for a coding agent

For the full agent-neutral task prompt, use [the migration prompt](agent-migration-prompt.md). Give your agent the self-contained [guide for AI agents](for-agents.md) first — it holds the authoritative schema, style, shell, and validation rules.

Copy this short prompt into your agent and fill in the workflow path and baseline run:

```text title="Short migration prompt" wrap
Migrate the build and test pipeline in <workflow path> to Shunter. Use <commit or CI run URL> as the baseline. Read the workflow, any scripts or reusable jobs it calls, and the project's build documentation. Identify what happens on success, failure, and each supported platform. Then add a Flowbook and a CI wrapper that can run beside the existing pipeline. Use the checked-in project scripts where they already express the build. Show how to validate and run the Flowbook locally. In your report, map every original job or step to its new location or explain why it is still in the original pipeline. Record the tests, artifacts, and failure paths you verified. Mark behavior you could not verify and name any decisions needed before switching the required CI checks.
```

Pick the closest [migration gallery example](migration-examples/README.md) and copy its structure and style. Follow [the first CI report walkthrough](ci.md#from-flowbook-to-your-first-ci-report) and keep the generated wrapper alongside the original CI until both match.

## Migration order

1. **Record the baseline.** Capture the commit, runner image or agent label, tool versions, matrix entries, and triggers. For each job, note its commands, working directories, shell, environment, conditions, and outputs (including reusable workflows, shared libraries, and actions). Record secret names and scopes, never values.
2. **Decide where each step belongs.**
   - **Flowbook:** portable configure, build, test, lint, and package steps.
   - **CI wrapper:** triggers, runner-allocating matrices, checkout, tool setup, caches, service containers, permissions, credentials, and provider-specific publishing or fingerprinting.
   - Preserve failure behavior, including steps that run after a failure. Keep any step without a clear equivalent in the wrapper and note it in the report.
3. **Validate and run locally.**
   - Match the CI OS family and tool versions when possible (for example, Linux under WSL for an Ubuntu job).
   - Validate every Flowbook with `shunt validate <flowbook>`. From a clean checkout, run `shunt run <flowbook> --flow main --ci none --html-log .shunter/report.html` and inspect the HTML report to confirm the check, build, and test stages ran together.
   - Confirm the expected tests actually ran (check JSON `testResults` against the JUnit `<testcase>` count).
   - See [Windows shell, multiline commands, and validation rules](for-agents.md#validate-and-run-until-green) in the agent guide for full edge-case handling.
4. **Compare old and new runs.** Run both pipelines on the same commit in separate workspaces. Compare matrix coverage, test names and outcomes, package contents, exit status, and logs/artifacts on failure. Deliberately break one test on a disposable branch to verify the migrated job fails and still publishes its report before switching required checks.

When migrating, mirror the source workflow's runners, matrix, action versions, and triggers rather than copying placeholder values from Shunter's starter examples. Keep local run outputs under `.shunter/` and remove them before committing — never commit `.shunter/` outputs or JUnit files, and do not modify `.gitignore` unless asked.

## Flowbook authoring style

- **Task settings live under `properties`:** put every task setting inside its `properties` mapping, including common settings (`environment`, `on-failure`, `timeout-seconds`, `artifacts`). Use `captured-output-variable` for process output capture and `output-variable` for task-specific results, and mark runtime-assigned variables `mutable: true`. See [Flowbook format](format.md#task-properties).
- **Anchor every Flow to `${FlowbookDir}`:** set flow-level `working-directory: ${FlowbookDir}` on every Flow, and use task-level directories only for steps that run elsewhere. Use built-in `${CurrentPlatform}` and `${CurrentArchitecture}` instead of shelling out to `uname -m`.
- **Prefer granular native tasks over monolithic scripts:** break multi-step shell or PowerShell blocks into discrete Shunter tasks (`download-file`, `extract-archive`, `create-archive`, `copy-files`, `delete-directory`, `check-file-directory`, `extract-text`, `if`/`fail-if`, `set-variable`, and single-purpose `run-command` steps) so the build structure is directly visible and step-debuggable in the Flow. Reserve inline scripts (`source: Inline`) for small, targeted operations that Shunter does not natively support.
- **Make Flows idempotent:** clean stale repo-local build or packaging directories with `delete-directory` (`delete-tree: true`, `fail-if-directory-doesnt-exist: false`, `allow-delete-unversioned-files-in-repo: true`), and guard external Git clones or local dependency installs with `if` (`mode: Compare`, `Exists`/`NotExists`).
- **Label with comments, keep generated names:** keep Shunter's generated task names where possible, place one `comment` task immediately above each step to describe what it does, and use blank comment spacers between logical steps.
- **One Flowbook at the repo root:** keep `<project>.flowbook` at the repository root unless the repo already has a CI folder convention.

For exact naming, comment-spacer, and conditional-chain rules with validated examples, see [Flowbook style for CI migrations](for-agents.md#flowbook-style-for-ci-migrations).

## Map jobs into Flows

- **Split by variant or stage:** prefer one Flow per build variant or job kind (`windows-build`, `ubuntu-build`, `sanitize`) or standalone stage (`install-dev`, `tests`, `lint`, `docs`), with a short main Flow calling them via `run-flow`. Keep each Flow under ~150 lines and at most two top-level `if` blocks.
- **Separate machine-specific tool paths:** use the executable from the source CI command as the default. For example, if CI runs `python`, use `Python: $settings{tools.python:-python}`. Use `$env{NAME:-default}` for CI-injected environment variables that also need a local fallback. Check that the default works on PATH and document any override needed on the local machine. See [machine settings](machine-settings.md).
- **Add a `Local Development` section when CI assumes a pre-configured runner:** keep the CI Flows clean and faithful to upstream CI, and add Flows under `section: Local Development` that check local tools (`check-dev-env` using native `load-environment`, `find-tool`, and `check-file-directory` with `on-failure: ContinueAndFail`, loading Visual Studio before checking VS-bundled tools like `cmake` and `ninja`), optionally install/stage dependencies idempotently under `.shunter/deps`, and configure the local environment (`find-tool` with `add-to-path: true` and `search-paths`, `load-environment` for `VisualStudio`, `Command`, or `DotEnv`, `set-environment`, or `run-flow` `variables`/`environment` overrides) before calling the exact same CI Flow via `run-flow`.
- **Keep GitHub Actions wrappers matrix-safe:** grant `contents: read`, `actions: read`, and `checks: write`; give each matrix cell a unique `artifact-name` and `test-report-name`; and add `id: shunter` plus a follow-up `Shunter HTML report` step using a YAML block scalar (`run: |`).
- **Split chained checks from tests:** when a script chains lint, format, or typecheck with tests (for example `xo && ava`), split checks into separate tasks with `on-failure: ContinueAndFail` so Shunter reports every failure in one run while still failing the run. Keep `tox`/`nox` environments isolated with one task per environment.
- **Keep matrices compact:** leave matrix cells in the wrapper and pass only variables the Flow commands actually read, as in the [OpenColorIO](migration-examples/opencolorio/README.md) and [Godot](migration-examples/godot/README.md) gallery examples:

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

Each matrix job invokes `shunt run main.flowbook --flow main --var BuildVariant=<matrix-value>`. Wrapper steps such as `setup-node` or `setup-python` select the runtime and need no Flow variable. A wrapper can also select a subset of tasks with `--task`, `--from`, `--to`, or `--selection`.

For the full Flow-calling, dispatch, and continuation rules, see [CI concept mapping](for-agents.md#ci-concept-mapping).

## Publish test results in the Shunter report

Attach an `artifacts` declaration inside `properties` on the task that produces the files or runs the tests. Each item accepts `path` (required glob), `type` (required: `file`, `junit`, `trx`, or `nunit`), `name` (optional), `required` (optional, default `true`), and `fail-on-failed-tests` (optional for test types, default `true`). For a build step that emits multiple optional files or logs, listing them together under `properties.artifacts` is more compact than creating one `publish-artifact` task per file; reserve standalone `publish-artifact` for glob `exclude` filters, `mode: LocalOnly`, or dedicated post-build staging (using slug-safe names with letters, digits, dots, underscores, or hyphens).

When the upstream test runner supports JUnit output (such as `pytest --junitxml`, `jest-junit`, or `ctest --output-junit`), add that flag on the test task only and attach the resulting file:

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

- **Use absolute Flowbook-based paths for CTest:** CTest resolves relative `--output-junit` paths against its build directory, so point both the flag and artifact to `${FlowbookDir}/.shunter/junit/...`.
- **Keep JUnit on the test task only:** never declare a JUnit file a command does not produce. If the command itself fails, Shunter does not add a second missing-artifact error.
- **Node, tox, and containerized tests:** append JUnit flags after `npm test --` when `npm test` only runs tests (or split checks and tests as in the [Node gallery Flowbook](migration-examples/node/node.flowbook)). For containerized tests, write XML into a mounted workspace path. For `pytest` under `tox` (including Windows `-x` escaping), see [Pytest under tox](for-agents.md#pytest-under-tox) in the agent guide.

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
