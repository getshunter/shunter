# Task reference

Task types are declared by the generated [Flowbook schema](../schema/flowbook.schema.json). This table lists each supported task type with its main task-specific properties. Put all task settings, including applicable common properties such as `enabled`, `on-failure`, `environment`, `timeout-seconds`, and retry settings, inside the task's `properties` mapping. Set `on-failure: ContinueAndFail` on independent checks to let later tasks run while keeping the overall run failed, or `on-failure: ContinueAndIgnore` to continue without failing the run. The schema is authoritative for valid fields and value types.

<!-- tasks-table:start -->
| Type | What it does | Properties |
| --- | --- | --- |
| `comment` | Add a note to the workflow; this task does not execute work. | `comment` |
| `run-command` | Run a command in a process and check its exit code. | `command`, `working-directory`, `expected-exit-code`, `log-output`, `wait-for-completion` |
| `create-directory` | Create a directory and any required parent directories. | `directory`, `create-parent-directories` |
| `check-file-directory` | Check whether a path exists and has the requested kind. | `path`, `kind`, `expectation` |
| `delete-directory` | Delete a directory tree after checking the target for safety. | `directory`, `delete-tree`, `fail-if-directory-doesnt-exist`, `allow-delete-unversioned-files-in-repo`, `allow-delete-versioned-files-in-repo` |
| `create-text-file` | Write text to a file, creating parent directories when configured. | `file-path`, `file-contents`, `overwrite` |
| `run-python` | Run a Python script or inline Python code in the Shunter worker or an external Python process. | `python-runtime`, `python-executable`, `source`, `path-to-python-script`, `inline-python-script`, `parameters`, `working-directory`, `unbuffered-output`, `expected-exit-code`, `log-output` |
| `set-variable` | Assign a literal, expanded text, or expression to a workflow variable. | `source`, `source-path`, `source-task`, `regex`, `regex-group`, `trim`, `variable-name`, `variable-value` |
| `construct-path` | Join path components using the selected path rules. | `input-var`, `output-var`, `expand-relative-to-base-path`, `make-canonical-path`, `add-trailing-backslash`, `remove-trailing-backslash` |
| `get-path-component` | Extract a selected component from a path. | `input-var`, `output-var`, `component` |
| `if` | Run child tasks when the configured condition is true. | `mode`, `left`, `operator`, `right`, `condition` |
| `else` | Run child tasks when the preceding If branch was not taken. | — |
| `else-if` | Run child tasks when earlier branches were not taken and this condition is true. | `mode`, `left`, `operator`, `right`, `condition` |
| `copy-files` | Copy or move files selected by the source path and filters. | `mode`, `exclude`, `overwrite`, `preserve-structure`, `fail-if-no-match`, `from-path`, `to-path` |
| `try` | Run child tasks and route failures to a matching Catch task. | — |
| `catch` | Run after a matching failure in the preceding Try block. | — |
| `finally` | Run cleanup tasks after the associated Try and Catch blocks. | — |
| `git-command` | Run a Git operation against a local repository. | `operation`, `local-repo`, `remote-repo`, `extra-options` |
| `run-powershell` | Run a script file or inline PowerShell code. | `powershell-version`, `powershell-executable`, `source`, `path-to-powershell-script`, `inline-powershell-script`, `parameters`, `working-directory`, `execution-policy`, `non-interactive`, `error-action-preference`, `expected-exit-code`, `log-output` |
| `fail` | Stop the current run with the configured failure message. | `message` |
| `export-log` | Export the current execution log in the selected format. | `export-log-format`, `export-to-log-file`, `errors-only`, `include-platform-info` |
| `run-flow` | Run another Flow, optionally from a selected Flowbook. | `flowbook`, `flow`, `variables` |
| `fail-if` | Fail the run when a comparison or Python condition is true. | `mode`, `message`, `left`, `operator`, `right`, `condition` |
| `group` | Organise child tasks into a named sequence. | — |
| `delete-files` | Delete matching files and optionally empty directories | `pattern`, `exclude`, `fail-if-no-match`, `remove-empty-directories` |
| `read-data-value` | Read a JSON, YAML, TOML, or INI value from a file or text into a variable. Objects and arrays become compact JSON text. | `source`, `file-path`, `text`, `format`, `path`, `output-variable`, `use-default`, `default` |
| `write-data-value` | Write a JSON, YAML, TOML, or INI value. YAML, TOML, and INI output drops comments and formatting. The write is atomic. | `file-path`, `format`, `path`, `value`, `value-type`, `create-missing` |
| `create-archive` | Create a ZIP or tar.gz archive. Auto uses .zip, .tar.gz, or .tgz and rejects other extensions. | `source`, `exclude`, `base-directory`, `destination`, `format`, `compression-level`, `overwrite` |
| `extract-archive` | Extract a ZIP or tar.gz archive into an absent or empty directory. Overwrite replaces files one at a time and is not atomic for the whole directory. | `archive-path`, `destination`, `format`, `overwrite` |
| `download-file` | Download a file over HTTP or HTTPS. Header values are not shown in reports. | `url`, `destination`, `sha256`, `overwrite`, `headers` |
| `publish-artifact` | Stage files beside the run report and publish using the CI provider when available. | `name`, `source`, `exclude`, `mode`, `required` |
| `for-each` | Execute child tasks for every item. Item, value, and index variables are scoped to the loop and restored afterwards. | `items-source`, `items`, `pattern`, `exclude`, `items-variable`, `delimiter`, `range-start`, `range-end`, `range-step`, `data-source`, `data-file-path`, `data-text`, `data-format`, `data-path`, `value-variable`, `file-path`, `comment-prefix`, `regex-input`, `regex-pattern`, `case-insensitive`, `capture-group`, `item-variable`, `index-variable`, `continue-on-item-failure` |
| `while` | Repeat child tasks while the configured condition evaluates to true. Index variable is scoped to the loop and restored afterwards. | `mode`, `left`, `operator`, `right`, `condition`, `index-variable`, `max-iterations`, `fail-on-max-iterations`, `continue-on-item-failure` |
| `repeat-until` | Execute child tasks at least once and repeat until the configured condition evaluates to true. Index variable is scoped to the loop and restored afterwards. | `mode`, `left`, `operator`, `right`, `condition`, `index-variable`, `max-iterations`, `fail-on-max-iterations`, `continue-on-item-failure` |
| `break` | Exit the innermost enclosing loop (For Each, While, or Repeat Until). | — |
| `continue` | Skip the rest of the current iteration and continue with the next iteration of the innermost enclosing loop. | — |
| `parallel` | Run independent child tasks concurrently, with bounded concurrency. | `max-parallel`, `fail-fast` |
| `calculate-file-hash` | Stream a regular file through SHA-256 and store its lowercase hexadecimal digest in a variable. | `file-path`, `output-variable` |
| `write-checksums` | Write deterministic SHA-256 checksum entries for files selected by a glob. | `pattern`, `exclude`, `base-directory`, `destination`, `overwrite` |
| `verify-checksums` | Verify a SHA-256 checksum file and reject unsafe or escaping paths. | `checksum-file`, `base-directory` |
| `create-directory-manifest` | Create a deterministic JSON inventory of a directory tree with file hashes and link targets. | `source-directory`, `exclude`, `manifest-file`, `overwrite` |
| `verify-directory-manifest` | Compare a directory tree with a Create Directory Manifest inventory. | `source-directory`, `manifest-file`, `exclude` |
| `compare-directories` | Compare relative paths, entry types and file contents in two directories. | `left-directory`, `right-directory`, `exclude` |
| `read-repository-state` | Capture structured Git commit, branch, history, and working tree status. | `repository-directory`, `output-variable`, `fail-if-dirty`, `fail-if-shallow` |
| `check-process-startup` | Launch an executable and confirm that it survives the observation interval. | `executable`, `arguments`, `working-directory`, `observation-seconds` |
| `read-file-metadata` | Read portable metadata for one regular file or directory. | `file-path`, `output-variable` |
| `read-test-report` | Parse a bounded JUnit XML report into structured test results. | `file-path`, `output-variable` |
| `extract-text` | Extract a regular-expression capture from UTF-8 text. | `file-path`, `text`, `pattern`, `capture-group`, `match-index`, `multiline`, `case-insensitive`, `output-variable` |
| `validate-data` | Validate JSON or YAML data against the supported local-reference Draft 7 JSON Schema subset. | `data-file`, `data-format`, `schema-file`, `output-variable` |
| `compare-data` | Compare JSON or YAML values structurally without modifying either input. | `left-file`, `left-format`, `right-file`, `right-format`, `output-variable` |
| `temporary-directory` | Run child tasks with a scoped temporary directory and clean it up afterwards. | `output-variable` |
| `sleep` | Wait for a configured duration in milliseconds without launching an external process. | `duration-milliseconds` |
| `log-message` | Emit a runtime message with expanded variables and optional CI provider annotation. | `message`, `level`, `fail-on-error` |
| `replace-text` | Replace literal text or regular-expression matches in a UTF-8 file atomically. | `file-path`, `output-path`, `find`, `replace`, `use-regex`, `case-insensitive`, `multiline`, `fail-if-no-match`, `count-variable` |
| `find-tool` | Locate an executable on PATH or extra search directories and optionally check its version. | `tool`, `search-paths`, `output-variable`, `version-arguments`, `version-pattern`, `version-capture-group`, `version-variable`, `directory-variable`, `add-to-path`, `fail-if-not-found` |
| `run-shell-script` | Run a POSIX shell script file or inline Bash/sh code. | `shell`, `shell-executable`, `source`, `path-to-shell-script`, `inline-shell-script`, `expand-variables`, `parameters`, `working-directory`, `fail-on-error`, `trace-commands`, `login-shell`, `expected-exit-code`, `log-output` |
| `http-request` | Send an HTTP or HTTPS request and check its status code. Header values and URL queries are omitted from reports. | `method`, `url`, `headers`, `body`, `body-file`, `expected-status-codes`, `output-variable`, `status-code-variable`, `response-file` |
| `wait-for-endpoint` | Poll an HTTP/HTTPS URL or TCP port until ready or the wait timeout expires. | `mode`, `url`, `expected-status-codes`, `headers`, `host`, `port`, `wait-timeout-seconds`, `poll-interval-milliseconds`, `request-timeout-seconds` |
| `merge-test-reports` | Merge JUnit XML, TRX, or NUnit XML test reports matched by a glob into one deterministic JUnit XML file and optional summary JSON. | `pattern`, `format`, `exclude`, `base-directory`, `destination`, `overwrite`, `fail-if-no-match`, `fail-on-test-failure`, `output-variable` |
| `set-environment` | Set, unset, or update PATH environment variables for subsequent tasks in this Flow and any Flows it calls. | `variables`, `prepend-path`, `append-path` |
| `load-environment` | Import environment variables from an activation command (such as VsDevCmd.bat or a virtualenv script), a .env file, or Visual Studio (MSVC) for subsequent tasks in this Flow and any Flows it calls. | `source`, `command`, `file-path`, `working-directory`, `arch`, `host-arch`, `toolset`, `vs-version`, `include-prerelease`, `only-changed`, `include-pattern`, `exclude-pattern` |

## Enum values

| Enum | Used by | Allowed values |
| --- | --- | --- |
| `PathComponent` | `get-path-component.component` | `Drive`, `ParentPath`, `FileName`, `FileBaseName`, `FileExtension` |
| `GitOperation` | `git-command.operation` | `Clone`, `Fetch`, `Pull`, `Clean`, `Checkout`, `Commit`, `Other` |
| `ExportLogFormat` | `export-log.export-log-format` | `HTML`, `XML` |
| `PathKind` | `check-file-directory.kind` | `Any`, `File`, `Directory` |
| `PathExpectation` | `check-file-directory.expectation` | `Exists`, `DoesNotExist` |
| `ConditionMode` | `if.mode`, `else-if.mode`, `fail-if.mode`, `while.mode`, `repeat-until.mode` | `Python`, `Compare` |
| `CompareOperator` | `if.operator`, `else-if.operator`, `fail-if.operator`, `while.operator`, `repeat-until.operator` | `Equals`, `NotEquals`, `Contains`, `NotContains`, `Matches`, `Exists`, `NotExists`, `Empty`, `NotEmpty`, `IsTrue`, `IsFalse` |
| `ValueSource` | `set-variable.source` | `Value`, `FileContents`, `TaskOutput` |
| `CopyMode` | `copy-files.mode` | `Copy`, `Move` |
| `DataFormat` | `read-data-value.format`, `write-data-value.format`, `for-each.data-format`, `validate-data.data-format`, `compare-data.left-format`, `compare-data.right-format` | `Auto`, `Json`, `Yaml`, `Toml`, `Ini` |
| `DataValueType` | `write-data-value.value-type` | `String`, `Number`, `Bool`, `Json`, `Null` |
| `PublishMode` | `publish-artifact.mode` | `Auto`, `LocalOnly` |
| `ItemsSource` | `for-each.items-source` | `List`, `Variable`, `Glob`, `FileLines`, `Range`, `Data`, `Regex` |
| `ArchiveFormat` | `create-archive.format`, `extract-archive.format` | `Auto`, `Zip`, `TarGz` |
| `PowershellVersion` | `run-powershell.powershell-version` | `PowerShell7`, `WindowsPowerShell51`, `Auto`, `Custom` |
| `FailureAction` | common: `on-failure` | `Stop`, `ContinueAndFail`, `ContinueAndIgnore` |
| `DataSource` | `read-data-value.source`, `for-each.data-source` | `File`, `Text` |
| `LogLevel` | `log-message.level` | `Info`, `Warning`, `Error` |
| `ShellKind` | `run-shell-script.shell` | `Auto`, `Bash`, `Sh`, `Zsh`, `Custom` |
| `HttpMethod` | `http-request.method` | `Get`, `Post`, `Put`, `Patch`, `Delete`, `Head` |
| `EndpointCheckMode` | `wait-for-endpoint.mode` | `Http`, `Tcp` |
| `EnvironmentSource` | `load-environment.source` | `Command`, `DotEnv`, `VisualStudio` |
| `PowershellExecutionPolicy` | `run-powershell.execution-policy` | `Default`, `Bypass`, `RemoteSigned`, `Unrestricted`, `AllSigned` |
| `PowershellErrorAction` | `run-powershell.error-action-preference` | `Stop`, `Continue`, `SilentlyContinue`, `Default` |
| `ScriptSource` | `run-python.source`, `run-powershell.source`, `run-shell-script.source` | `Inline`, `File` |
| `PythonRuntime` | `run-python.python-runtime` | `Worker`, `External` |
| `TestReportFormat` | `merge-test-reports.format` | `Auto`, `JUnit`, `Trx`, `NUnit` |
<!-- tasks-table:end -->

## Multiline commands and variable escapes

Multiline `run-command` commands execute every line through the platform shell and use the final line's exit status; they do not fail fast. Keep each task to one logical step, and split independent commands into separate tasks. In command text, `$${` produces a literal `${` without expansion, so `$${name}` becomes `${name}`. `$$${A}` becomes `$${A}` because a dollar before the escape is ordinary text. Only `${` is escapable, so `$$env{NAME}` and `$$settings{key}` expand after the leading `$`, while `$${settings.x}` stays literal. Inline Python and PowerShell script bodies are passed through verbatim; pass Flow values through task `environment` and read them as `os.environ["NAME"]` or `$env:NAME`.

## If chains

For an `if`/`else-if`/`else` chain, place its single label comment immediately above `if`; `else-if` and `else` must directly follow the previous chain member without comments. Label executable children inside each branch normally.

## Conditions and Flow variables

`if` and `else-if` conditions are Python expressions. Shunter evaluates the expression and takes the branch when its result is truthy. Flow variables are strings in the `variables` mapping, so read one with `variables.get("Name")`; for example, `variables.get("RunTests") == "true"`. The expression also has `env` (process environment mapping), `task` and `workflow` namespaces, the `flow` API object, and Python built-ins. Variable interpolation such as `${Name}` is expanded before Python evaluation.

See [Flowbook format](format.md) for document structure, variable syntax, and examples. The [control-flow sample](../samples/control-flow.flowbook) demonstrates conditions, groups, Flow calls, and error handling; the [CMake starter](../samples/cmake-starter/build.flowbook) and [Node starter](../samples/node-starter/build.flowbook) show project build steps.
