# Shunter

Shunter is an editor and debugger for CI workflows. Write a Flowbook, then author, run, break, inspect, fix and rerun it locally in the desktop app; run that same file with the free `shunt` runner in CI. This is for Windows/C++ teams and mixed Windows/Linux teams whose long or flaky builds are hard to reproduce from CI logs. The Flowbook holds build logic while a small provider wrapper selects the CI runner and credentials, so moving platforms means adapting that wrapper rather than rewriting the build.

The desktop preview is proprietary. It is free for personal, open-source and evaluation use; commercial desktop use is through pilots. The runner and Action are free for everyone.

> **Downloads:** [Shunter 0.3.0.1191](https://github.com/getshunter/shunter/releases/tag/v0.3.0.1191)

**Planned for paid customers:** private hosting for interactive Shunter logs,
with a direct link from each supported CI platform's job page. Teams will be
able to track Flow and task durations over time and see which steps are slowing
their builds down. Log hosting will be optional.

## What you can do

- Edit YAML Flowbooks in a desktop task tree and typed Inspector.
- Run all or part of a Flowbook on your own machine.
- Set breakpoints, step through tasks and nested Flows, and inspect variables and output.
- Inspect task CPU, memory and process details where supported.
- Export HTML, JSON and Markdown run records.
- Run the same Flowbook with `shunt run` locally or in CI.
- Undo and redo Inspector edits, task structure and clipboard operations, Flow and Section edits, variables and collections, and Search replacements.
- Generate provider setup files. GitHub Actions is validated end to end; other providers are experimental.

## Platforms

| Platform | Desktop | Runner | CI status |
| --- | --- | --- | --- |
| Windows x64 | Supported | Supported | GitHub Actions supported; others experimental |
| Linux x64 | AppImage, built on Ubuntu 24.04 | Supported; Ubuntu 22.04 build floor | GitHub Actions supported; others experimental |
| macOS | Not supported | Not supported | — |

The Linux desktop AppImage's practical glibc floor follows its Ubuntu 24.04 build environment. The exact minimum glibc version has not been measured.

## Preview downloads

Download **Shunter 0.3.0.1191** from the [release page](https://github.com/getshunter/shunter/releases/tag/v0.3.0.1191).

- [ShunterSetup-0.3.0.1191.exe](https://github.com/getshunter/shunter/releases/download/v0.3.0.1191/ShunterSetup-0.3.0.1191.exe) · [SHA-256](https://github.com/getshunter/shunter/releases/download/v0.3.0.1191/ShunterSetup-0.3.0.1191.exe.sha256)
- [shunt-0.3.0.1191-windows-x64.zip](https://github.com/getshunter/shunter/releases/download/v0.3.0.1191/shunt-0.3.0.1191-windows-x64.zip) · [SHA-256](https://github.com/getshunter/shunter/releases/download/v0.3.0.1191/shunt-0.3.0.1191-windows-x64.zip.sha256)
- [Shunter-0.3.0.1191-x86_64.AppImage](https://github.com/getshunter/shunter/releases/download/v0.3.0.1191/Shunter-0.3.0.1191-x86_64.AppImage) · [SHA-256](https://github.com/getshunter/shunter/releases/download/v0.3.0.1191/Shunter-0.3.0.1191-x86_64.AppImage.sha256)
- [shunt-0.3.0.1191-linux-x64.tar.gz](https://github.com/getshunter/shunter/releases/download/v0.3.0.1191/shunt-0.3.0.1191-linux-x64.tar.gz) · [SHA-256](https://github.com/getshunter/shunter/releases/download/v0.3.0.1191/shunt-0.3.0.1191-linux-x64.tar.gz.sha256)

Every downloadable package has a `.sha256` sidecar containing one LF-terminated line in `<hexadecimal SHA-256><two spaces><filename>` format. Verify checksums against the sidecar downloaded from the same trusted release page; a checksum does not prove publisher identity. The first preview is unsigned.

### Verify downloads

Windows PowerShell:

```powershell
(Get-FileHash .\shunt-0.3.0.1191-windows-x64.zip -Algorithm SHA256).Hash.ToLower()
Get-Content .\shunt-0.3.0.1191-windows-x64.zip.sha256
(Get-FileHash .\ShunterSetup-0.3.0.1191.exe -Algorithm SHA256).Hash.ToLower()
Get-Content .\ShunterSetup-0.3.0.1191.exe.sha256
```

Compare the printed hash with the first field in the sidecar. Linux, from the directory containing both files:

```sh
sha256sum -c shunt-0.3.0.1191-linux-x64.tar.gz.sha256
sha256sum -c Shunter-0.3.0.1191-x86_64.AppImage.sha256
```

### Install the desktop preview

On Windows, run `ShunterSetup-0.3.0.1191.exe`. The preview is unsigned, so Windows SmartScreen may warn that the publisher is unknown. If you choose to proceed, use **More info** then **Run anyway**. Your organization may block unsigned software.

On Linux, download the AppImage, then:

```sh
chmod +x Shunter-0.3.0.1191-x86_64.AppImage
./Shunter-0.3.0.1191-x86_64.AppImage
```

AppImages do not register file types automatically; desktop integration tools can register `.flowbook` files when you integrate the AppImage. For manual registration, run `xdg-mime default io.github.getshunter.Shunter.desktop application/x-shunter-flowbook` and `update-mime-database ~/.local/share/mime`.

## Five-minute first run

1. Install and open Shunter using the steps above.
2. Download the [public samples](https://github.com/getshunter/shunter/tree/main/samples) to a folder, keeping `debugger-child.flowbook` beside `debugger.flowbook`. Open `debugger.flowbook` from **File > Open Flowbook...**. The sample performs local file and variable tasks; inspect it before running.
3. In the task tree, select a task and use **Toggle Breakpoint** from its context menu. Choose **Run Flow** from the toolbar/menu.
4. When execution pauses, use **Step Over** or **Continue**. Select the paused task and inspect its **Variables**, **Environment**, and **Output** in the Debug Inspector. The run log shows completed task output.
5. Right-click a task and choose **Run Selected Task** to rerun just that task, or **Run From Selected Task** to rerun the remaining range. Remove the breakpoint with **Toggle Breakpoint**.
6. Run the same file headlessly after installing the runner archive:

   ```sh
   shunt run samples/debugger.flowbook
   ```

   Add `--flow <id-or-name>` when the Flowbook has multiple Flows and you want to select one. Use `shunt --help` for the complete option list.

### GitHub Actions

Add this workflow after the Flowbook is committed. Use the current runner version from [`docs/runner-version.txt`](docs/runner-version.txt), and adjust the file path. The Action requires `version` and `file`; `repository` defaults to `getshunter/shunter`, and `flow` is optional.

```yaml
name: Shunter
on: [push, pull_request]
permissions:
  contents: read
jobs:
  flow:
    runs-on: ubuntu-22.04
    steps:
      - uses: actions/checkout@v4
      - uses: getshunter/shunter-action@v1
        with:
          version: '0.3.0.1191' # current published runner; see docs/runner-version.txt
          file: path/to/build.flowbook
          flow: Build
          report: .shunter/report.html
```

| Name | Purpose |
| --- | --- |
| `version` | Required exact runner release version. |
| `repository` | Runner release repository (default `getshunter/shunter`); override for another release host. |
| `file` | Required Flowbook path relative to the checkout. |
| `flow` | Optional Flow ID or name. |
| `variables` | Optional newline-separated `name=value` entries. |
| `report` | HTML report path (default `.shunter/report.html`; JSON and Markdown use the same stem). |
| `artifact-name` | Optional HTML artifact name. |
| `report-url` output | URL for the uploaded HTML report artifact. |

See the [Action repository](https://github.com/getshunter/shunter-action).

## CI pause behaviour

`shunt run` accepts `--break <id|path|workflow:id>`, `--break-on-failure` and `--pause-timeout <minutes|Ns|Nm>`. These options work in local and headless CI runs. A paused runner prints a console notice and waits; the CI job remains occupied and its normal job timeout still applies. By default each pause lasts 15 minutes; timeout is configurable from 1 second to 60 minutes, after which the headless run resumes. Ctrl+C cancels. There is not yet a desktop attach to a CI run or a relay. See [known limitations](docs/known-limitations.md).

## Documentation

- [Quick start](docs/quick-start.md)
- [Your first Flowbook](docs/your-first-flowbook.md)
- [Running in CI](docs/ci.md)
- [Migrate an existing CI build](docs/migrate-ci.md)
- [CLI reference](docs/cli.md)
- [Task reference](docs/tasks.md)
- [Flowbook format](docs/format.md) and [JSON Schema](schema/flowbook.schema.json)
- [What Shunter does](docs/trust.md)
- [Known limitations](docs/known-limitations.md)
- [Feedback and support](docs/feedback.md)
- [Samples and how to run them](samples/README.md)
- [Security policy](SECURITY.md) and [threat model](docs/threat-model.md)
- [Changelog](CHANGELOG.md)

## Help and security

Ask product and usage questions in [GitHub Discussions](https://github.com/getshunter/shunter/discussions). Report bugs in [Issues](https://github.com/getshunter/shunter/issues). Report vulnerabilities using [private vulnerability reporting](https://github.com/getshunter/shunter/security/advisories/new).
