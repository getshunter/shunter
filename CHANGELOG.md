# Changelog

## 0.3.0.1191 (2026-11-29)

### Desktop debugger

- Edit Flowbooks in a visual task tree with typed Inspector fields, validation and YAML persistence.
- Run a whole Flow, selected tasks or from a selected task; pause at breakpoints, step through nested Flows and inspect variables, environment and output.
- Browse recorded execution history and task output; inspect live and recorded CPU, memory and process information on supported platforms.
- Search and replace across Flowbooks, including undo and redo of the last replacement.

### Runner

- Run Flowbooks from the standalone `shunt` executable with the `shunt run <flowbook>` command.
- Execute commands, scripts, file and archive operations, conditions, retries, timeouts, nested Flows, bounded Parallel tasks and data/report tasks.
- Give waited-for command tasks empty stdin so interactive prompts fail immediately.
- Bundle a pinned relocatable Python runtime in runner archives.

### CI integration

- Install a pinned runner through the GitHub Action, cache it, and publish HTML reports, requested artifacts and a job summary.
- Generate setup wrappers for GitHub Actions, GitLab, Azure Pipelines, Jenkins and Bamboo. Only GitHub is validated end to end; the other providers remain experimental.
- Pause headless runs at breakpoints or stopping failures with a configurable timeout.

### Reports

- Export HTML, JSON and Markdown run reports with task output, status, timeline, inputs and artifacts.
- Publish CI summaries and supported provider annotations; parse supported test result formats.

### Resource monitoring

- Track process CPU and memory information during supported process tasks, with live views and recorded resource summaries.

### Security

- Mark Flowbook values with `sensitive` and automatically recognize common secret-like names; mask sensitive values across runner, report and debugger surfaces.
- Package standalone runners with SHA-256 sidecars and third-party notices.
