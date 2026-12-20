# Shunter CI migration prompt

Use this prompt with any coding agent: Codex, Claude Code, Cursor, Copilot, Grok, or another tool.

## Full prompt

```text title="Full CI migration prompt" wrap
Migrate this repository's existing CI build and test behavior into Shunter Flowbooks. Do not assume any prior context.

1. Read the agent guide first:
   https://github.com/getshunter/shunter/blob/main/docs/for-agents.md
   (or the checked-out docs/for-agents.md) and read the authoritative schema via
   `shunt schema` or https://getshunter.github.io/schema/flowbook.schema.json.
   Do not invent fields or task types. Pick the closest migration gallery example
   (https://getshunter.github.io/docs/migration-examples/) and follow the first CI
   report walkthrough (https://getshunter.github.io/docs/ci/#from-flowbook-to-your-first-ci-report).

2. Inventory the existing CI configuration (GitHub Actions, GitLab CI, Jenkins,
   Azure Pipelines, AppVeyor, etc.) and every build/test script it calls. Follow
   reusable workflows, shared libraries, and composite actions far enough to record
   triggers, jobs, matrix entries, environments, conditions, tests, artifacts, and
   failure behavior. Record secret names only, never values.

3. Create Flowbooks and a CI wrapper beside the existing CI (do not alter original
   CI files unless explicitly asked):
   - Follow all schema, style, comment-label, spacer, and Flow-organization rules
     in `for-agents.md` (put all task settings under `properties`, set flow-level
     `working-directory: ${FlowbookDir}`, mark runtime-assigned variables
     `mutable: true`, use `${CurrentPlatform}`/`${CurrentArchitecture}` instead of
     `uname -m`, keep generated task names, decompose monolithic shell/PowerShell
     blocks into granular native Shunter tasks and single-purpose `run-command`
     steps, reserve inline scripts with `source: Inline` for small targeted
     operations not natively supported by Shunter, make cleanup/clone steps
     idempotent, and split chained checks from tests with
     `on-failure: ContinueAndFail`).
   - Put the local entry Flow first with `id: main`. Use it to call the
     applicable local stages in dependency order. CI jobs can select individual
     stages for their matrix or to transfer artifacts between jobs.
   - When upstream CI relies on CI-provided environment variables, pre-activated
     toolchains (such as MSVC `VsDevCmd.bat`), or pre-installed SDK paths, keep
     the CI Flows faithful to upstream CI and add a `section: Local Development`
     group with: local wrapper Flow(s) that configure the local environment once
     (`find-tool` with `add-to-path: true` and `search-paths`, `load-environment`
     with `source: VisualStudio`/`Command`/`DotEnv`, `set-environment`, or
     `run-flow` `variables`/`environment` overrides) and call the same CI Flow
     via `run-flow`, a `check-dev-env` Flow (using native tasks with
     `on-failure: ContinueAndFail`, loading Visual Studio before checking
     VS-bundled tools like `cmake`/`ninja`), and idempotent opt-in local
     dependency setup under `.shunter/deps` (never mutating system directories).
   - Keep provider scheduling, runner setup, caches, services, credentials, and
     publishing in the wrapper; mirror the source workflow's runners, matrix,
     action versions, and triggers. For GitHub Actions matrices, grant
     `contents: read`, `actions: read`, and `checks: write`, set unique per-cell
     `artifact-name` and `test-report-name`, and add `id: shunter` plus a
     `Shunter HTML report` step using a YAML block scalar (`run: |`).
   - Use `$settings{tools.<name>:-<upstream-default>}` for machine-specific tools
     and `$env{NAME:-default}` for CI-injected environment variables that need a
     fallback.
   - Write local HTML reports to `.shunter/report.html` and direct JUnit output
     under `.shunter/`; attach JUnit only to test tasks that actually emit it.

4. Validate and run locally until green:
   - Validate each submitted Flowbook, then run
     `shunt run <flowbook> --flow main --ci none --html-log .shunter/report.html`
     from a clean checkout. Check that this run starts from the expected
     working directory, uses the intended tools, and performs the full local
     build and test sequence without artifacts from an earlier run. Record
     any settings or inputs needed to reproduce it.
   - Read the HTML and JSON reports and verify JSON `testResults` matches the
     JUnit `<testcase>` count (zero is a defect) and the runner's own total.
   - If a task fails for a reason outside the Flowbook, run the upstream CI
     command directly on the same machine to distinguish upstream/platform gaps
     from Flowbook defects without editing project files.
   - Remove temporary `.shunter/` and JUnit outputs before finishing (never commit
     run outputs or modify `.gitignore` unless asked).

5. Report a mapping table from every original job/step to its Flowbook task or
   wrapper location, including verified tests/artifacts, gaps, assumptions,
   unverified behavior, whether the first run passed, and how many validate/run
   cycles were needed.

6. Safety: never read, print, or commit secret values; never push changes; do not
   modify git config or original CI files unless asked.
```

## Small-context variant

```text title="Small-context CI migration prompt" wrap
Read the Authoring checklist, Flowbook style for CI migrations, CI concept mapping,
Validate and run until green, and Common mistakes sections of:
https://github.com/getshunter/shunter/blob/main/docs/for-agents.md
(or checked-out docs/for-agents.md) and consult `shunt schema` for each task type
you use. If neither the guide URL nor local guide is readable, stop and report that
the format contract could not be read rather than guessing schema keys.

Then follow steps 2–6 of the Full CI migration prompt above: inventory existing CI,
create Flowbooks and a companion wrapper following the guide's rules, validate and
run locally until green, verify JUnit test counts, clean up `.shunter/` outputs,
and report the step-by-step mapping and any gaps.
```
