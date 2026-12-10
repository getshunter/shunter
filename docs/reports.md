# Build reports

Every Shunter run — local or in CI — produces a single, self-contained HTML report with no server, account, or SaaS dashboard required. Open it straight from a GitHub Actions job summary, attach it to a bug report, or inspect it offline in any browser.

**[Open the live interactive example report](https://getshunter.github.io/examples/build-report.html)** to explore a real failed build with its task tree, console output, timing chart, variables, and host context.

## Why a self-contained HTML report

Traditional CI logs dump thousands of lines of flat console text into a single stream, forcing you to scroll, expand collapsed sections, and guess where time went. Shunter structures every run around your Flowbook’s task tree:

- **Zero infrastructure:** one portable `.html` file with inline styles, interactive filtering, search, and built-in Light/Dark themes.
- **Same view locally and in CI:** the report you open on your workstation after `shunt run` has the exact same layout as the artifact uploaded by CI.
- **Immediate failure triage:** jump straight to failed tasks — including continued `on-failure: ContinueAndFail` checks — without hunting through passing output.

## What’s inside the report

| Tab | What it shows |
| --- | --- |
| **Execution** | Resizable Flow outline tree with **All tasks** / **Failed only** filters, search across task names and captured output, grouped loop iterations, and a detail pane showing the command, working directory, exit code, retry attempts, and searchable console output (**Find error**, **Last error**, **Copy output**, **Wrap lines**). |
| **Failures** | Dedicated triage view collecting every failure in the run (including continued check failures), paired with a top-of-report **Review failures** banner. |
| **Timing** | Elapsed-time waterfall chart showing when each task started, how long it ran, where parallel tasks overlapped, and which step failed (highlighted in red). |
| **Test results** | Parsed JUnit, TRX, and NUnit test counts, pass/fail breakdown, and failure details attached to the test task. *(Shown when the run collects test-result artifacts.)* |
| **Artifacts** | Declared project artifacts and paths staged by the run. *(Shown when the run declares artifacts.)* |
| **Variables** | Flow variables and machine settings provenance (`Default` vs. `Settings file`) with automatic redaction of sensitive values. |
| **Machine & context** | Runner OS, hardware, working directory, and CI context. *(Omit with `--no-platform-info`.)* |

## Generating reports locally and in CI

### Local runs

By default, `shunt run` writes `<flowbook-stem>-<run-id>.html` beside the root Flowbook. Use CLI flags to control report output:

```sh
# Write the HTML report and sidecars to a chosen path
shunt run build.flowbook --html-log .shunter/report.html

# Omit host OS and hardware inventory from the report
shunt run build.flowbook --no-platform-info

# Disable automatic report export
shunt run build.flowbook --no-html-log
```

Desktop runs keep their reports automatically in execution history.

### CI runs

In GitHub Actions, `getshunter/shunter-action@v1` uploads the HTML report as a single unarchived artifact (`archive: false`) and adds a **Shunter report** link directly to the Markdown job summary — even when the Flow fails. See [Running in CI](ci.md) for GitHub Actions and other provider report locations.

## Machine-readable sidecars

Alongside the `.html` report, `shunt` writes companion files sharing the same stem:

- **`.json`** — structured run status (`runStatus`, `errorMessage`), per-task status, exit codes, retry attempts, variables, machine settings provenance, timings, and `testResults` counts. Ideal for scripts and AI agent validation loops.
- **`.md`** — concise Markdown summary used by `shunt publish-summary` and CI job summaries.
- **`.junit`** — sanitized JUnit XML when test results are collected.

## Redaction and safe sharing

Mark secret variables with `sensitive: true` in your Flowbook and avoid printing secrets from commands. Shunter masks explicitly sensitive values and recognized secret names across console output and all report formats.

Because reports still contain commands, working directories, file paths, captured output, and artifact links, always review a report before sharing it publicly or attaching it to an external issue. See [Trust and security](trust.md#where-data-goes) and the [Threat model](threat-model.md#reports-and-sharing) for details.
