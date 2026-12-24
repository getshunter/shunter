# Changelog

## 0.9.0.1520 (2026-12-25)
### Reports

- Deduplicated unchanged nested Flow scopes against their preceding scope in the same Flowbook and defaulted modified nested scopes in the HTML run report **Variables** tab to show only changed variables, with a toggle to view all inherited variables.

## 0.9.0.1510 (2026-12-24)
### Desktop app

- Styled the external-change reload banner with high-contrast light/dark warning styling and added an opt-in setting in **Settings → General → Window** to automatically reload unchanged Flowbooks modified on disk while still prompting for unsaved changes, deletions, or load errors.
- Replaced the single-line Description field in the **Edit Variable** dialog with a multiline word-wrapped editor.

### Reports

- Folded unchanged nested Flow scopes in the HTML run report **Variables** tab to reduce repetition.

## 0.9.0.1491 (2026-12-22)
### Tasks and runner

- Added support for Windows long paths (>260 characters) in glob expansion and embedded a `longPathAware` Windows manifest in `shunter` and `shunt`.
- Expanded **`Copy Files`** to accept multiple newline-separated source paths and glob patterns.
- Expanded **`Merge Test Reports`** to accept Visual Studio TRX and NUnit XML reports alongside JUnit XML, with a new **`Format`** (`Auto`, `JUnit`, `Trx`, `NUnit`) option that auto-detects the format from the XML root element by default.
- Allowed **`Comment`** tasks as children of **`Parallel`** containers.
- Validated enum common properties in Flowbook source validation and listed allowed values in load error messages.

## 0.9.0.1483 (2026-12-21)
### Desktop app

- Added single-flow drag-and-drop task reordering in the Flow editor (`WorkflowEditor`).
- Upgraded the inline script editor with theme-aware PowerShell, Python, Shell, and Batch syntax highlighting, line numbers, smart indentation, inline **Find** (`Ctrl+F`), word-wrap toggle, a multiline **Evaluated Preview** tab for expanding scripts, concise Inspector summaries, and an **Extract to File** flow that saves an inline script and switches the task to file-backed mode in one undoable edit.
- Replaced the session-only Environment scope toggle with layered **Global** and **This Flowbook** environment overrides, per-row enable/disable checkboxes, scope switching, scoped **Reset**, and persistence of non-sensitive overrides across restarts (keeping sensitive values session-only).
- Added a **Flowbook** column before **Flow** in **Execution History** so runs from multiple open Flowbooks are clearly distinguished, with disambiguated names and full-path tooltips across live and restored runs.
- Floated the Task Toolbox tile add button to prevent hover resizing.

### Tasks and runner

- Added **`While`**, **`Repeat Until`**, **`Break`**, and **`Continue`** loop control tasks, supporting both `Compare` and `Python` condition modes, scoped loop index variables, and configurable `max-iterations` guards.
- Expanded **`For Each`** with custom `delimiter` support and four new item sources—**`FileLines`** (with optional `comment-prefix`), **`Range`** (`range-start`, `range-end`, `range-step`), **`Data`** (JSON/YAML/TOML/INI via `data-path` and `value-variable`), and **`Regex`** (`regex-pattern`, `case-insensitive`, `capture-group`).
- Added scoped **`Set Environment`** and **`Load Environment`** tasks (supporting activation commands, `.env` files, and `VisualStudio` developer environments), environment overrides on **`Run Flow`**, and `directory-variable` / `add-to-path` options on **`Find Tool`**.
- Unified inline and file-backed script selection into a **`Source`** (`Inline` / `File`) property across **`Run PowerShell`**, **`Run Shell Script`**, and **`Run Python Script`**, with exit-code and log parity for PowerShell.
- Expanded **`Run PowerShell`** with `Auto` / `Custom` version selection (`powershell-executable`), `execution-policy`, `non-interactive`, and `error-action-preference` (including `PSNativeCommandUseErrorActionPreference` on PowerShell 7+ while preserving `param(...)` named arguments and exit codes).
- Expanded **`Run Shell Script`** with `Custom` shell executable support, `expand-variables`, `trace-commands`, and `login-shell`.
- Added an external-process **`Python Runtime`** option (**Built-in (Shunter)** vs **System / Custom Python**) to **`Run Python Script`**, supporting custom interpreters (such as virtualenvs), `parameters`, `working-directory`, `Parallel` execution, and resource usage tracking.
- Supported default fallbacks for environment variable references (`$env{NAME:-default}`).

### Reports

- Updated HTML run reports with the official Shunter icon and a signal block strip.

### CI integration

- Made `getshunter/shunter-action` matrix-safe by generating unique per-job project artifact bundle names so parallel matrix cells do not collide.
- Replaced the hardcoded `Shunter unit tests` GitHub Check Run name with a project-neutral default (`Test results`, or `Test results (<artifact-name>)`) and added an optional `test-report-name` input.
- Switched `shunter-action` on Windows to run `shunt` and summary publication under native `pwsh` instead of Git Bash, preventing `/usr/bin/link` from shadowing MSVC's `link.exe`.
- Added a dedicated **Shunter HTML report** step to generated GitHub Actions templates and documentation so the HTML report link appears directly on individual job pages.

## 0.9.0.1461 (2026-12-19)
### Desktop app

- Added railway-styled run status animations in the Inspector Run Status Card with a new **Appearance** setting to choose or disable the animation style.
- Updated Flowbook document icons in the navigator and run views to match the Shunter app icon with crisp vector rendering.

### Runner

- Recognized Windows App Execution Aliases (such as Microsoft Store installations of PowerShell 7 / `pwsh`) when resolving executables on `PATH`, fixing false missing-tool errors in **Run PowerShell** and other command checks.

### Security and releases

- Added consolidated `SHA256SUMS` files with detached GPG signatures (`SHA256SUMS.asc`) to releases, published the Shunter release signing public key (`SHUNTER-RELEASE-KEY.asc`, mirrored at `https://getshunter.github.io/release-key.asc` and `keys.openpgp.org`), and updated `SECURITY.md` and the download guide with GPG verification instructions.
- Updated Bitshifter company, support contact, and governing-law details across the desktop EULA, third-party notices, installer, and runner licenses.

## 0.9.0.1447 (2026-12-19)
### Desktop app

- Pressing `F10` or `F11` while idle now starts debugging from the top of the active Flow (pausing before the first executable task) and continues as **Step Over** / **Step Into** once running.
- Rebound **Run Selected Task(s)** to `Ctrl+Enter` across the toolbar, **Run** menu, and task context menu while preserving `Ctrl+Enter` newline insertion in the search/replace panel.
- Defaulted the **Open Flowbook** dialog to the bundled samples folder when no previous folder is remembered or the remembered folder no longer exists.

### Reports

- Colored the **Slowest tasks** bars in HTML run reports by task status (failed, warning, and skipped) to match the timing waterfall.

## 0.9.0.1437 (2026-12-17)
### Desktop app

- Added an **Environment** tab next to **Machine Settings** in the Inspector for temporary session environment overrides without modifying Flowbooks or machine settings. Supports `Set`, `Prepend` (default for `PATH`), `Append`, and `Unset` modes, Flowbook-scoped (default) or session-wide scope, folder picking, `${...}` expansion with live previews, an inherited-variables toggle, and design-time preview integration.
- Stopping a run now clears Flow editor execution status indicators while keeping the stopped run in the Execution Log and History, and added a **Clear Run Status** action to the **Run** menu, task outline context menu, and a contextual clear icon in the status column header.
- Compacted Flow editor task indentation and collapsed the root disclosure gutter for flat Flows so top-level tasks align flush under the **Task** header while nested Flows keep disclosure arrows.
- Refined the Flow editor breakpoint gutter and headers with a hollow red breakpoint header icon and tooltip, hover previews on breakpoint cells and rows, and a muted red stop-sign octagon for the **On failure** header.

### Runner and CI integration

- Applied temporary session environment overrides consistently across child processes, Python scripting, sensitive-value redaction, and task execution metadata.
- Updated CI documentation to reflect live Windows and Linux validation for GitHub Actions, GitLab CI, Azure Pipelines, and Jenkins integrations and generated wrappers.

## 0.9.0.1413 (2026-12-15)
### Desktop app

- Replaced silent auto-save when closing modified Flowbooks or exiting Shunter with **Save / Discard / Cancel** prompts (plus **Save All / Discard All** when multiple Flowbooks have unsaved changes).
- Choosing **Save** on an untitled Flowbook now opens **Save As** instead of auto-creating `Untitled.flowbook`, and pending Inspector edits are committed before checking for unsaved changes.

### CI integration and runner

- Emit provider-native collapsible task log groups in `shunt` console output for GitHub Actions, Azure DevOps, and GitLab CI.
- Disable automatic ANSI color on Jenkins and Bamboo where escape codes are not rendered by default, and flush `stdout` on task lifecycle boundaries for live CI log streaming.
- Filter CI error annotations to leaf failed tasks (including exit code and failure detail), avoid printing duplicate raw Markdown summaries to `stdout` when no native summary channel exists, and show retry backoff delays cleanly in console output.

## 0.4.0.1409 (2026-12-11)
### Reports

- Added custom branding and styling for self-contained HTML reports, supporting custom CSS, organization or project brand names, optional `http(s)` brand links, and light/dark Base64-inlined header logos.
- Configurable via CLI flags (`--report-css`, `--report-brand`, `--report-brand-url`, `--report-logo`, `--report-logo-dark`), `SHUNTER_REPORT_*` environment variables, or automatic repository-level `.shunter/report.yml` and `.shunter/report.css` files shared across CLI, Desktop, and CI runs.
- Linked the default HTML report header and footer to the Shunter website (`https://getshunter.github.io/`).

## 0.4.0.1405 (2026-12-11)
### Desktop debugger

- Redesigned the **Variables** tab with labeled toolbar buttons, live filtering (`Ctrl+F`), inline value editing, nested `/` groups and sub-groups, `Ctrl+Up`/`Ctrl+Down` reordering, and moved **Machine Settings** onto its own Inspector tab.
- Upgraded the **Flows** tab with labeled toolbar buttons, nested `/` sections, a **Run** action on each Flow's context menu, and multi-flow selection to run selected Flows in Flowbook order or selection order.
- Refreshed the **Debug** and **Watch** tabs with themed badge icons, live filtering (`Ctrl+F`), copy/remove shortcuts, a non-editable **Add Watch** variable picker, and full recursive expansion of `${...}` variables and `$settings{...}` machine settings in **Watch** (while keeping sensitive values masked).
- Added a joined **Flat** toggle beside **Failed only** in the Execution Log to view only leaf failed tasks without parent containers, along with a **Show in Hierarchy** context menu action and renamed the task menu's **Reveal in Log** to **Show in Execution Log**.
- Upgraded the Inspector run indicator into a live **Run Status Card** showing an animated running indicator, root Flow name, start time, live elapsed duration, active task name, and clickable failure and warning count pills.

## 0.4.0.1391 (2026-12-10)
### Maintenance

- Populate GitHub Release descriptions directly from the release's `CHANGELOG.md` section and improve release packaging and publication diagnostics.

## 0.4.0.1384 (2026-12-10)
### Desktop debugger

- Redesigned the Task Toolbox with category chips, compact layout, preview footer, drop indicator and HiDPI vector task icons.
- Added **Run-Stopping** and **All Failures** modes to Break on Task Failure, and moved failure-pause recovery controls into a central banner.
- Simplified the Execution Log hierarchy, moved Task Info actions to a context menu, auto-collapsed completed tasks and returned to the top-level Flow when a run finishes in a sub-Flow.
- Added **Find References** for machine settings, a console font preference in Settings and an **About Shunter** dialog with license and third-party notice views.

### Tasks and runner

- Added **Compare** mode (including `IsTrue` and `IsFalse` operators) to `If`, `Else If` and `Fail If` tasks, plus Python condition helpers (`v`, `flow.vars`, `is_true`, `is_false`, `exists`, `has_line`).
- Added CI-oriented toolbox tasks and expanded `Read/Write Data Value`, `Read Repository State`, `Run Flow`, `Run PowerShell` (`working-directory`) and `Publish Artifact` (`required`).
- Normalized repository-relative paths and added warnings for local paths in `shunt ci-setup`.

### Reports

- Upgraded HTML run reports with a clearer task hierarchy, detail panel, Failures/Warnings/Muted classification, task summary strip and Test Results tab.
- Sanitized invalid UTF-8 bytes when exporting HTML, Markdown and JUnit reports.

### Packaging and licensing

- Bundled verbatim LGPL-3.0 and GPL-3.0 license texts, desktop EULA and updated third-party notices in the Windows installer, Linux AppImage and standalone runner archives, and added public legal documentation.

## 0.3.0.1226 (2026-12-01)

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
