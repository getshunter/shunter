# Task reference

Task types are declared by the generated [Flowbook schema](../schema/flowbook.schema.json). This table lists each type available in the preview with its main task-specific properties. Put all task settings, including applicable common properties such as `enabled`, `stop-on-failure`, `fail-run-on-failure`, `environment`, `timeout-seconds`, and retry settings, inside the task's `properties` mapping. Set `stop-on-failure: false` with `fail-run-on-failure: true` on independent checks to let later tasks run while keeping the overall run failed. `fail-run-on-failure` only has an effect when `stop-on-failure` is false. The schema is authoritative for valid fields and value types.

| Type | What it does | Main properties |
| --- | --- | --- |
| `comment` | Adds a note without executing work. | `comment` |
| `run-command` | Runs a process and checks its exit code. | `command`, `working-directory`, `expected-exit-code`, `wait-for-completion` |
| `create-directory` | Creates a directory and its parents. | `directory`, `create-parent-directories` |
| `check-file-directory` | Checks whether a path exists and has the requested kind. | `path`, `kind`, `expectation` |
| `delete-directory` | Deletes a directory tree after safety checks. | `directory`, `delete-tree`, repository deletion options |
| `create-text-file` | Writes text to a file. | `file-path`, `file-contents`, `overwrite` |
| `run-python` | Runs a Python script or inline code. | `run-python-script`, `path-to-python-script`, `run-inline-python-script`, `inline-python-script` |
| `set-variable` | Assigns a literal, expanded text, an expression, file contents, or text extracted from a prior task's logged output. For `source: TaskOutput`, an empty `source-task` selects the previous executed task in the same flow/call/iteration; otherwise it selects that task ID. The source is the task's combined logged output (stdout and stderr when logging is enabled), not its `output-variable`. A non-empty `regex` selects the numbered `regex-group` (default 1); no match fails the task. Use `captured-output-variable` plus `extract-text` when you need a task's captured process output independently of its logged presentation, or need `extract-text`'s UTF-8, match-index, multiline, or case-insensitive options. | `variable-name`, `variable-value`, `source`, `source-task`, `regex`, `regex-group` |
| `construct-path` | Joins path components using selected path rules. | `input-var`, `output-var`, path normalization options |
| `get-path-component` | Extracts a selected component from a path. | `input-var`, `output-var`, `component` |
| `if` | Runs child tasks when a Python expression is true. | `condition` |
| `else-if` | Runs a branch when earlier branches were not taken and its condition is true. | `condition` |
| `else` | Runs when the preceding `if` chain did not take a branch. | — |
| `copy-files` | Copies or moves files selected by a path and filters. | `mode`, `from-path`, `to-path`, `exclude`, `overwrite` |
| `try` | Runs child tasks and routes failures to a matching `catch`. | — |
| `catch` | Runs after a failure in the preceding `try` block. | — |
| `finally` | Runs cleanup tasks after the associated `try` and `catch`. | — |
| `git-command` | Runs a Git operation against a local repository. | `operation`, `local-repo`, `remote-repo`, `extra-options` |
| `run-powershell` | Runs a PowerShell script file or inline code. | `powershell-version`, script path or inline script, `parameters` |
| `fail` | Stops the current run with a configured failure. | `message` |
| `export-log` | Exports the current execution log. | `export-log-format`, `export-to-log-file`, `errors-only` |
| `run-flow` | Calls another Flow, optionally in another Flowbook. Continued check failures inside the called Flow leave this task completed while the run fails; a stopping failure makes this task fail. | `flow`, `flowbook` |
| `fail-if` | Fails when a comparison or Python condition is true. | `mode`, `left`, `operator`, `right`, `condition`, `message` |
| `group` | Organizes child tasks into a named sequence. | — |
| `delete-files` | Deletes files selected by a glob. | `pattern`, `exclude`, `remove-empty-directories` |
| `read-data-value` | Reads JSON or YAML data into a variable. | `file-path`, `format`, `path`, `output-variable` |
| `write-data-value` | Writes a JSON or YAML value atomically. | `file-path`, `format`, `path`, `value`, `value-type` |
| `create-archive` | Creates a ZIP or tar.gz archive. | `source`, `destination`, `format`, `exclude` |
| `extract-archive` | Extracts a ZIP or tar.gz archive. | `archive-path`, `destination`, `format`, `overwrite` |
| `download-file` | Downloads a file over HTTP or HTTPS. | `url`, `destination`, `sha256`, `headers` |
| `publish-artifact` | Stages files beside the run report for CI collection. | `name`, `source`, `exclude`, `mode` |
| `for-each` | Runs child tasks for each item in a list, variable, or glob. | `items-source`, `items`, `pattern`, `items-variable`, `item-variable` |
| `parallel` | Runs independent child tasks concurrently with a concurrency limit. | `max-parallel`, `fail-fast` |
| `calculate-file-hash` | Calculates a SHA-256 file digest. | `file-path`, `output-variable` |
| `write-checksums` | Writes deterministic SHA-256 entries for selected files. | `pattern`, `exclude`, `base-directory`, `destination` |
| `verify-checksums` | Verifies a SHA-256 checksum file. | `checksum-file`, `base-directory` |
| `create-directory-manifest` | Writes a deterministic inventory of a directory tree. | `source-directory`, `exclude`, `manifest-file` |
| `verify-directory-manifest` | Compares a directory with a manifest. | `source-directory`, `manifest-file`, `exclude` |
| `compare-directories` | Compares relative paths, entry types, and file contents. | `left-directory`, `right-directory`, `exclude` |
| `read-repository-state` | Captures Git commit, branch, and working-tree status. | `repository-directory`, `output-variable` |
| `check-process-startup` | Confirms that a launched process survives an observation interval. | `executable`, `arguments`, `working-directory`, `observation-seconds` |
| `read-file-metadata` | Reads portable metadata for one file or directory. | `file-path`, `output-variable` |
| `read-test-report` | Parses a bounded JUnit XML report. | `file-path`, `output-variable` |
| `extract-text` | Extracts a regular-expression capture from UTF-8 text supplied directly or through a file, failing if there is no match or selected capture. Pair a prior process task's `captured-output-variable` with `text: "${Captured}"` to extract captured process output without depending on logged output. | `file-path` or `text`, `pattern`, `capture-group`, `output-variable` |
| `validate-data` | Validates JSON or YAML against the supported local-reference JSON Schema subset. | `data-file`, `data-format`, `schema-file`, `output-variable` |
| `compare-data` | Compares JSON or YAML values structurally. | `left-file`, `left-format`, `right-file`, `right-format` |
| `temporary-directory` | Runs child tasks in a scoped temporary directory and removes it afterwards. | `output-variable` |
| `sleep` | Waits natively for a configured duration in milliseconds without launching a child process. | `duration-milliseconds` |

### Multiline commands and variable escapes

Multiline `run-command` commands execute every line through the platform shell and use the final line's exit status; they do not fail fast. Keep each task to one logical step, and split independent commands into separate tasks. In command text, `$${` produces a literal `${` without expansion, so `$${name}` becomes `${name}`. `$$${A}` becomes `$${A}` because a dollar before the escape is ordinary text. Only `${` is escapable, so `$$env{NAME}` and `$$settings{key}` expand after the leading `$`, while `$${settings.x}` stays literal. Inline Python and PowerShell script bodies are passed through verbatim; pass Flow values through task `environment` and read them as `os.environ["NAME"]` or `$env:NAME`.

### If chains

For an `if`/`else-if`/`else` chain, place its single label comment immediately above `if`; `else-if` and `else` must directly follow the previous chain member without comments. Label executable children inside each branch normally.

### Conditions and Flow variables

`if` and `else-if` conditions are Python expressions. Shunter evaluates the expression and takes the branch when its result is truthy. Flow variables are strings in the `variables` mapping, so read one with `variables.get("Name")`; for example, `variables.get("RunTests") == "true"`. The expression also has `env` (process environment mapping), `task` and `workflow` namespaces, the `flow` API object, and Python built-ins. Variable interpolation such as `${Name}` is expanded before Python evaluation.

See [Flowbook format](format.md) for document structure, variable syntax, and examples. The [control-flow sample](../samples/control-flow.flowbook) demonstrates conditions, groups, Flow calls, and error handling; the [CMake starter](../samples/cmake-starter/build.flowbook) and [Node starter](../samples/node-starter/build.flowbook) show project build steps.
