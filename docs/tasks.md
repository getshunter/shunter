# Task reference

Task types are declared by the generated [Flowbook schema](../schema/flowbook.schema.json). This table lists each type available in the preview with its main task-specific properties. Put all task settings, including applicable common properties such as `enabled`, `stop-on-failure`, `fail-run-on-failure`, `environment`, `timeout-seconds`, and retry settings, inside the task's `properties` mapping. Set `stop-on-failure: false` with `fail-run-on-failure: true` on independent checks to let later tasks run while keeping the overall run failed. `fail-run-on-failure` only has an effect when `stop-on-failure` is false. The schema is authoritative for valid fields and value types.

<!-- tasks-table:start -->
| Type | What it does | Properties |
| --- | --- | --- |
| `comment` | Add a note to the workflow; this task does not execute work. | `comment` |
| `run-command` | Run a command in a process and check its exit code. | `command`, `working-directory`, `expected-exit-code`, `log-output`, `wait-for-completion` |
| `create-directory` | Create a directory and any required parent directories. | `directory`, `create-parent-directories` |
| `check-file-directory` | Check whether a path exists and has the requested kind. | `path`, `kind`, `expectation` |
| `delete-directory` | Delete a directory tree after checking the target for safety. | `directory`, `delete-tree`, `fail-if-directory-doesnt-exist`, `allow-delete-unversioned-files-in-repo`, `allow-delete-versioned-files-in-repo` |
| `create-text-file` | Write text to a file, creating parent directories when configured. | `file-path`, `file-contents`, `overwrite` |
| `run-python` | Run a Python script or inline Python code in the worker. | `run-python-script`, `path-to-python-script`, `run-inline-python-script`, `inline-python-script` |
| `set-variable` | Assign a literal, expanded text, or expression to a workflow variable. | `source`, `source-path`, `source-task`, `regex`, `regex-group`, `trim`, `variable-name`, `variable-value` |
| `construct-path` | Join path components using the selected path rules. | `input-var`, `output-var`, `expand-relative-to-base-path`, `make-canonical-path`, `add-trailing-backslash`, `remove-trailing-backslash` |
| `get-path-component` | Extract a selected component from a path. | `input-var`, `output-var`, `component` |
| `if` | Run child tasks when the configured condition is true. | `condition` |
| `else` | Run child tasks when the preceding If branch was not taken. | — |
| `else-if` | Run child tasks when earlier branches were not taken and this condition is true. | `condition` |
| `copy-files` | Copy or move files selected by the source path and filters. | `mode`, `exclude`, `overwrite`, `preserve-structure`, `fail-if-no-match`, `from-path`, `to-path` |
| `try` | Run child tasks and route failures to a matching Catch task. | — |
| `catch` | Run after a matching failure in the preceding Try block. | — |
| `finally` | Run cleanup tasks after the associated Try and Catch blocks. | — |
| `git-command` | Run a Git operation against a local repository. | `operation`, `local-repo`, `remote-repo`, `extra-options` |
| `run-powershell` | Run a script file or inline PowerShell code. | `powershell-version`, `run-powershell-script`, `path-to-powershell-script`, `run-inline-powershell-script`, `inline-powershell-script`, `parameters` |
| `fail` | Stop the current run with the configured failure message. | `message` |
| `export-log` | Export the current execution log in the selected format. | `export-log-format`, `export-to-log-file`, `errors-only`, `include-platform-info` |
| `run-flow` | Run another Flow, optionally from a selected Flowbook. | `flowbook`, `flow` |
| `fail-if` | Fail the run when a comparison or Python condition is true. | `mode`, `message`, `left`, `operator`, `right`, `condition` |
| `group` | Organise child tasks into a named sequence. | — |
| `delete-files` | Delete matching files and optionally empty directories | `pattern`, `exclude`, `fail-if-no-match`, `remove-empty-directories` |
| `read-data-value` | Read a JSON or YAML value into a variable. Objects and arrays become compact JSON text. | `file-path`, `format`, `path`, `output-variable`, `use-default`, `default` |
| `write-data-value` | Write a JSON or YAML value. YAML output drops comments and formatting. The write is atomic. | `file-path`, `format`, `path`, `value`, `value-type`, `create-missing` |
| `create-archive` | Create a ZIP or tar.gz archive. Auto uses .zip, .tar.gz, or .tgz and rejects other extensions. | `source`, `exclude`, `base-directory`, `destination`, `format`, `compression-level`, `overwrite` |
| `extract-archive` | Extract a ZIP or tar.gz archive into an absent or empty directory. Overwrite replaces files one at a time and is not atomic for the whole directory. | `archive-path`, `destination`, `format`, `overwrite` |
| `download-file` | Download a file over HTTP or HTTPS. Header values are not shown in reports. | `url`, `destination`, `sha256`, `overwrite`, `headers` |
| `publish-artifact` | Stage files beside the run report and publish using the CI provider when available. | `name`, `source`, `exclude`, `mode` |
| `for-each` | Execute child tasks for every item. Item and index variables are scoped to the loop and restored afterwards. | `items-source`, `items`, `pattern`, `exclude`, `items-variable`, `item-variable`, `index-variable`, `continue-on-item-failure` |
| `parallel` | Run independent child tasks concurrently, with bounded concurrency. | `max-parallel`, `fail-fast` |
| `calculate-file-hash` | Stream a regular file through SHA-256 and store its lowercase hexadecimal digest in a variable. | `file-path`, `output-variable` |
| `write-checksums` | Write deterministic SHA-256 checksum entries for files selected by a glob. | `pattern`, `exclude`, `base-directory`, `destination`, `overwrite` |
| `verify-checksums` | Verify a SHA-256 checksum file and reject unsafe or escaping paths. | `checksum-file`, `base-directory` |
| `create-directory-manifest` | Create a deterministic JSON inventory of a directory tree with file hashes and link targets. | `source-directory`, `exclude`, `manifest-file`, `overwrite` |
| `verify-directory-manifest` | Compare a directory tree with a Create Directory Manifest inventory. | `source-directory`, `manifest-file`, `exclude` |
| `compare-directories` | Compare relative paths, entry types and file contents in two directories. | `left-directory`, `right-directory`, `exclude` |
| `read-repository-state` | Capture structured Git commit, branch and working tree status. | `repository-directory`, `output-variable` |
| `check-process-startup` | Launch an executable and confirm that it survives the observation interval. | `executable`, `arguments`, `working-directory`, `observation-seconds` |
| `read-file-metadata` | Read portable metadata for one regular file or directory. | `file-path`, `output-variable` |
| `read-test-report` | Parse a bounded JUnit XML report into structured test results. | `file-path`, `output-variable` |
| `extract-text` | Extract a regular-expression capture from UTF-8 text. | `file-path`, `text`, `pattern`, `capture-group`, `match-index`, `multiline`, `case-insensitive`, `output-variable` |
| `validate-data` | Validate JSON or YAML data against the supported local-reference Draft 7 JSON Schema subset. | `data-file`, `data-format`, `schema-file`, `output-variable` |
| `compare-data` | Compare JSON or YAML values structurally without modifying either input. | `left-file`, `left-format`, `right-file`, `right-format`, `output-variable` |
| `temporary-directory` | Run child tasks with a scoped temporary directory and clean it up afterwards. | `output-variable` |
| `sleep` | Wait for a configured duration in milliseconds without launching an external process. | `duration-milliseconds` |
<!-- tasks-table:end -->

## Multiline commands and variable escapes

Multiline `run-command` commands execute every line through the platform shell and use the final line's exit status; they do not fail fast. Keep each task to one logical step, and split independent commands into separate tasks. In command text, `$${` produces a literal `${` without expansion, so `$${name}` becomes `${name}`. `$$${A}` becomes `$${A}` because a dollar before the escape is ordinary text. Only `${` is escapable, so `$$env{NAME}` and `$$settings{key}` expand after the leading `$`, while `$${settings.x}` stays literal. Inline Python and PowerShell script bodies are passed through verbatim; pass Flow values through task `environment` and read them as `os.environ["NAME"]` or `$env:NAME`.

## If chains

For an `if`/`else-if`/`else` chain, place its single label comment immediately above `if`; `else-if` and `else` must directly follow the previous chain member without comments. Label executable children inside each branch normally.

## Conditions and Flow variables

`if` and `else-if` conditions are Python expressions. Shunter evaluates the expression and takes the branch when its result is truthy. Flow variables are strings in the `variables` mapping, so read one with `variables.get("Name")`; for example, `variables.get("RunTests") == "true"`. The expression also has `env` (process environment mapping), `task` and `workflow` namespaces, the `flow` API object, and Python built-ins. Variable interpolation such as `${Name}` is expanded before Python evaluation.

See [Flowbook format](format.md) for document structure, variable syntax, and examples. The [control-flow sample](../samples/control-flow.flowbook) demonstrates conditions, groups, Flow calls, and error handling; the [CMake starter](../samples/cmake-starter/build.flowbook) and [Node starter](../samples/node-starter/build.flowbook) show project build steps.
