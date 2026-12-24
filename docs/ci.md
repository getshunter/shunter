# Running in CI

Use the same Flowbook locally and in your CI job. The runner writes HTML, JSON, Markdown, and JUnit reports for every run; in GitHub Actions, the Shunter Action uploads the HTML report as an unarchived artifact and links it from the job summary.

If you are migrating an existing pipeline rather than starting fresh, see the [CI migration guide](migrate-ci.md) for worked GitHub Actions, Jenkins, and AppVeyor examples.

## GitHub Actions

Commit your Flowbook, then add a workflow such as `.github/workflows/shunter.yml`:

```yaml
name: Shunter
on: [push, pull_request]
permissions:
  contents: read
  actions: read
  checks: write
jobs:
  build:
    runs-on: ubuntu-24.04
    steps:
      - uses: actions/checkout@v4
      - name: Run Flowbook
        id: shunter
        uses: getshunter/shunter-action@v1
        with:
          version: ${{ vars.SHUNT_RUNNER_VERSION || '0.9.0.1520' }}
          file: build.flowbook
          flow: Build
      - name: Shunter HTML report
        if: always() && steps.shunter.outputs.report-url != ''
        shell: bash
        run: |
          echo "Open Shunter HTML report: ${{ steps.shunter.outputs.report-url }}"
```

Grant `contents: read` so checkout can read the repository, `actions: read` so the test reporter can download the uploaded JUnit artifact, and `checks: write` so it can publish the GitHub test check. The action configures the reporter with `fail-on-error: false`; missing reporter permissions can leave the check unpublished without turning the Shunter step into a failure.

Set `SHUNT_RUNNER_VERSION` to an exact four-part runner release compatible with your Flowbook. The action release (`@v1`) and runner release are versioned separately. Every input is a string:

| Input | Required | Default | Purpose |
| --- | --- | --- | --- |
| `version` | Yes | — | Exact four-part shunt release version. |
| `repository` | Yes | `getshunter/shunter` | Owner/repository containing the shunt release assets. |
| `file` | Yes | — | Flowbook path relative to the checkout. |
| `flow` | No | Empty | Flow ID or name; empty selects the Flowbook default. |
| `variables` | No | Empty | Newline-separated `name=value` Flow variable overrides. |
| `report` | No | `.shunter/report.html` | HTML report destination; JSON and Markdown sidecars share its stem. |
| `artifact-name` | No | Empty | Optional HTML artifact basename; empty generates a unique name. Set a unique per-cell slug in matrix jobs. |
| `test-report-name` | No | `Test results` | Optional GitHub check name for JUnit test results (set a per-cell name in matrix jobs). |

When using a job matrix, toolchain setup steps (such as `actions/setup-node` or `actions/setup-python`) select the runtime for each job, so the Flow does not need a variable for it. Pass a Flow variable only when a Flow command reads it, such as a tox environment, build configuration, or CMake preset. See the [Action README](https://github.com/getshunter/shunter-action#github-actions) for outputs.

The action installs or restores the selected runner, runs the Flowbook, uploads the HTML report with `actions/upload-artifact@v7` using `archive: false`, and writes a Markdown step summary containing a **Shunter report** link. A failed Flow still publishes its report and leaves the job failed. Declared project artifacts are uploaded separately; when JUnit files are collected, the action can publish them as a GitHub test check.

The Shunter run page shows the final result, duration, task and Flow outline, test counts when available, and failure details. Open the uploaded HTML artifact for full task output, timings, variables, and artifact references (see [Build reports](reports.md) for a full tour). Review reports before sharing because they may contain commands, paths, output, and artifact links.

## Other CI providers

`shunt ci-setup <provider> <flowbook>` generates a provider wrapper from the current CI templates. The generated [wrapper files](ci-examples/README.md) cover GitHub Actions, GitLab CI, Azure Pipelines, Jenkins Pipeline, and Bamboo Specs. For AppVeyor, use the [documented AppVeyor wrapper](#appveyor-wrapper-template) below. They install a pinned runner and configure the provider's artifact or summary mechanism where available. Provider configuration, credentials, retention, and access remain controlled by that CI service.

| Provider | What the generated setup does | Validation status |
| --- | --- | --- |
| GitHub Actions | The public Action installs and caches the runner, uploads the HTML report and declared artifacts, and writes a job summary with links. | Public Action and generated wrappers validated live on Windows and Linux. |
| GitLab CI | Generated wrapper installs and runs `shunt`, collects reports and artifacts, and exposes a report link. | Integration and generated wrappers validated live on Windows and Linux. |
| Azure Pipelines | Generated wrapper installs and runs `shunt`, uploads reports, and writes native summary and failure annotations. | Integration and generated wrappers validated live on Windows and Linux. |
| Jenkins | Generated Pipeline archives reports, supports optional HTML Publisher, and collects JUnit. | Integration and generated wrappers validated live on Windows and Linux (local Docker controller with HTML Publisher and JUnit plugins). |
| Bamboo | Generated Specs run the runner and collect report artifacts. | Generated locally; live Bamboo validation is pending. |

The templates do not make Shunter a replacement for the CI provider. Review generated configuration before committing it, then verify it in a disposable project. See [known limitations](known-limitations.md) for additional context.

## From Flowbook to your first CI report

1. Choose the closest [migration gallery example](migration-examples/README.md) and copy its structure and style. When migrating an existing workflow, mirror its runner images, matrix, action versions, and triggers rather than copying placeholder values from these examples.
2. Validate and run locally first. For local migration runs, write reports to `--html-log .shunter/report.html` and direct test-runner JUnit output under `.shunter/`, then remove generated outputs before committing.
3. Commit the Flowbook and its wrapper alongside the original CI configuration, keeping the original in place while you compare results. Pin the runner to `0.9.0.1520` (or another published exact release) and push a branch.
4. Open the report at your provider's report location:
   - **GitHub Actions**: Open the workflow run summary and click the **Shunter report** link (or download the unarchived HTML artifact).
   - **GitLab CI**: Open the job's **Artifacts** browser or exposed report link.
   - **Azure Pipelines**: Open the pipeline run **Summary** / **Extensions** tab and published build artifacts.
   - **Jenkins**: Open the build's **Build Artifacts** (or the HTML Publisher report link if enabled).
   - **Bamboo**: Open the plan build's **Artifacts** tab.
   - **AppVeyor**: Open the build's **Artifacts** tab (`Shunter reports`).

A migration is not finished until the wrapper exists alongside the original CI. Generated wrapper files for each supported provider are available in [ci-examples](ci-examples/README.md).

## AppVeyor wrapper template

`shunt ci-setup` does not generate an AppVeyor target. Save this as `appveyor.yml` and adjust `build.flowbook` and `Build` to your Flowbook. Set `SHUNTER_REPOSITORY` only when using a private runner repository. The wrapper installs runner `0.9.0.1520`, verifies its SHA-256 checksum, preserves Shunt's exit code, and publishes available reports even when the Flow fails.

```yaml
version: 1.0.{build}
image: Visual Studio 2022
build_script:
  - ps: |
      $ErrorActionPreference = 'Stop'
      New-Item -ItemType Directory -Force .shunter | Out-Null
      $version = '0.9.0.1520'
      $asset = "shunt-$version-windows-x64.zip"
      $url = "https://github.com/getshunter/shunter/releases/download/v$version/$asset"
      Invoke-WebRequest -UseBasicParsing -Uri $url -OutFile ".shunter/$asset"
      $checksum = (Invoke-WebRequest -UseBasicParsing -Uri "$url.sha256").Content
      $expected = ($checksum.Trim() -split '\s+')[0]
      $actual = (Get-FileHash -LiteralPath ".shunter/$asset" -Algorithm SHA256).Hash
      if ($expected -notmatch '^[a-fA-F0-9]{64}$' -or $actual -ne $expected) { throw 'Runner SHA256 verification failed' }
      Expand-Archive -LiteralPath ".shunter/$asset" -DestinationPath .shunter/runner -Force
      $runner = (Resolve-Path '.shunter/runner/bin/shunt.exe').Path
      if ((& $runner --version) -ne "shunt $version" -or $LASTEXITCODE -ne 0) { throw 'Runner version verification failed' }
      & $runner build.flowbook --flow Build --html-log .shunter/report.html --ci appveyor
      if ($LASTEXITCODE -ne 0) { throw "Shunt failed with exit code $LASTEXITCODE" }
artifacts:
  - path: .shunter\report.*
    name: Shunter reports
    type: zip
  - path: .shunter\artifacts\**\*
    name: Flowbook artifacts
    type: zip
```

See [CI migration guidance](migrate-ci.md) for JUnit and declared artifact details.
