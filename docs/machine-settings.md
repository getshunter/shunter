# Machine settings

Machine settings let a committed Flowbook keep a portable tool name while each machine supplies a different executable path. Ignore machine settings when the upstream command works as written; for example, a `python` default needs no override on a machine where `python` selects the intended interpreter.

A settings file is UTF-8 YAML with `version: 1` and a nested `settings:` map. Scalar values are referenced with dotted keys, such as `tools.python`. Optional `sensitive:` entries identify values that reports must redact. Map keys cannot contain dots, colons, or braces.

```yaml
version: 1
settings:
  tools:
    python: C:/Python/python.exe
```

In `$settings{tools.python:-python3}`, use the configured `tools.python` value when present and otherwise use `python3`. `$${` escapes only `${`, so `$$settings{tools.python}` is `$` followed by that value and `$${settings.x}` stays literal text. The JSON report separates the settings file and selection source from each setting value. `inputs.settings.values[]` uses state `default` for a fallback, `available` for a configured nonempty value, `empty` for a configured empty value, and `unavailable` for a missing required value; ordinary Flow variable rows can show source `Machine settings` and state `available` after expansion. References without a default require the key. For example, a fallback run includes:

```json
"settings": {
  "file": "",
  "source": "default values",
  "values": [{
    "name": "tools.python",
    "group": "Machine settings",
    "source": "Default",
    "state": "default",
    "sensitive": false,
    "specified": "python3",
    "expanded": "python3"
  }]
}
```

Use the `tools.<name>` convention for executable names and paths, such as `tools.python`, `tools.python3`, or `tools.cmake`. Use a platform namespace such as `windows.cmake` when the path is specific to one platform. Keep the upstream command as the default. On Windows, `python3` may resolve to the Microsoft Store alias and exit with code 9009; keep that upstream default and set `tools.python3` (or `tools.python`) locally. Record the alias failure as a platform gap instead of changing the default.

For example, a Flowbook can define `Python: $settings{tools.python:-python3}` and use `${Python} -m pytest`. A Windows machine can store this override in `.shunter/settings.local.yml`:

```yaml
version: 1
settings:
  tools:
    python: C:/Python312/python.exe
```

In the report, the `inputs.settings` block records the selected file and selection source, while its `values` rows distinguish a fallback (`source: Default`, `state: default`) from a configured setting (`source: Settings file`, usually `state: available`). The Flow variable row records the expanded value separately. The local settings file is machine-specific and must not be committed.

The desktop Machine settings section can set a value with **Set on this machine...**. The CLI selects settings in this order: explicit `--settings <file>`, `SHUNTER_MACHINE_SETTINGS`, then `.shunter/settings.local.yml` at the Flowbook's git root (or Flowbook directory when it is outside a git checkout), if that file exists. An unreadable or invalid selected file fails the run. The local file must not be committed.

The desktop app uses an explicit project settings selection first, then `SHUNTER_MACHINE_SETTINGS`, then `.shunter/settings.local.yml` in the project. This local file is a machine-specific file and should not be committed with project changes.

See [CLI options](cli.md#environment-variables) and the [agent guide](for-agents.md) for examples using machine-specific tool names.
