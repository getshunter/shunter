# Running in CI

Use the same Flowbook locally and in your CI job. The runner writes HTML, JSON, Markdown, and JUnit reports beside the Flowbook by default. For local migration runs, prefer `--html-log .shunter/report.html` and direct test-runner JUnit output under `.shunter/`; ensure those directories exist, then remove generated outputs before committing the Flowbook and wrapper. In the GitHub Action, the HTML report is uploaded as a single unarchived artifact and linked from the Markdown job summary.

If you already have a pipeline, follow the [CI migration guide](migrate-ci.md) for worked GitHub Actions, Jenkins, and AppVeyor examples.

When migrating an existing workflow, mirror its runner images, matrix, action versions, and triggers. The values in these examples are placeholders for a new setup, not pins to copy over an existing pipeline.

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
    runs-on: ubuntu-22.04
    strategy:
      matrix:
        node: ['20', '22']
    steps:
      - uses: actions/checkout@v4
      - name: Run Flowbook
        uses: getshunter/shunter-action@v1
        with:
          version: ${{ vars.SHUNT_RUNNER_VERSION || '0.3.0.1191' }}
          file: build.flowbook
          flow: Build
```

Grant `contents: read` so checkout can read the repository, `actions: read` so the test reporter can download the uploaded JUnit artifact, and `checks: write` so it can publish the GitHub test check. The action configures the reporter with `fail-on-error: false`; missing reporter permissions can leave the check unpublished without turning the Shunter step into a failure. Set `SHUNT_RUNNER_VERSION` to an exact four-part runner release compatible with your Flowbook. The action release (`@v1`) and runner release are versioned separately. Every input is a string:

| Input | Required | Default | Purpose |
| --- | --- | --- | --- |
| `version` | Yes | — | Exact four-part shunt release version. |
| `repository` | Yes | `getshunter/shunter` | Owner/repository containing the shunt release assets. |
| `file` | Yes | — | Flowbook path relative to the checkout. |
| `flow` | No | Empty | Flow ID or name; empty selects the Flowbook default. |
| `variables` | No | Empty | Newline-separated `name=value` Flow variable overrides. |
| `report` | No | `.shunter/report.html` | HTML report destination; JSON and Markdown sidecars share its stem. |
| `artifact-name` | No | Empty | Optional HTML artifact basename; empty generates a unique name. |

The `setup-node` step selects the Node version for each matrix job, so the Flow needs no Node version variable. Pass a Flow variable only when a Flow command reads it, such as a tox environment, build configuration or CMake preset. See the [Action README](https://github.com/getshunter/shunter-action#github-actions) for outputs.

The action installs or restores the selected runner, runs the Flowbook, uploads the HTML report with `actions/upload-artifact@v7` using `archive: false`, and writes a Markdown step summary containing the report artifact link. A failed Flow still publishes its report and leaves the job failed. Declared project artifacts are uploaded separately; when JUnit files are collected, the action can publish them as a GitHub test check.

The Shunter run page shows the final result, duration, task and Flow outline, test counts when available, and failure details. Open the uploaded HTML artifact for full task output, timings, variables, and artifact references. Review reports before sharing because they may contain commands, paths, output, and artifact links.

The GitHub job summary includes a **Shunter report** link to the unarchived HTML artifact.

## Other CI providers

`shunt ci-setup <provider> <flowbook>` generates a provider wrapper from the current CI templates. The generated [wrapper files](ci-examples/README.md) cover GitHub Actions, GitLab CI, Azure Pipelines, Jenkins Pipeline, and Bamboo Specs. For AppVeyor, use the [documented AppVeyor wrapper](#appveyor-wrapper-template). They install a pinned runner and configure the provider's artifact or summary mechanism where available. Provider configuration, credentials, retention, and access remain controlled by that CI service.

| Provider | What the generated setup does | Validation status |
| --- | --- | --- |
| GitHub Actions | The public Action installs and caches the runner, uploads the HTML report and declared artifacts, and writes a job summary with links. | Action validated on hosted runners; gallery wrapper is generated locally, not live-tested. |
| GitLab CI | Generated wrapper installs and runs `shunt`, collects reports and artifacts, and exposes a report link. | Generated locally; experimental, live provider validation pending. |
| Azure Pipelines | Generated wrapper installs and runs `shunt`, uploads reports, and writes native summary and failure annotations. | Generated locally; experimental, live provider validation pending. |
| Jenkins | Generated Pipeline archives reports, supports optional HTML Publisher, and collects JUnit. | Generated locally; plugin behavior and live validation for these examples are pending. |
| Bamboo | Generated Specs run the runner and collect report artifacts. | Generated locally; live Bamboo validation is pending. |

The templates do not make Shunter a replacement for the CI provider. Review generated configuration before committing it, then verify it in a disposable project. See [known limitations](known-limitations.md) for additional context.

## AppVeyor wrapper template

Save this as `appveyor.yml` and adjust `build.flowbook` and `Build` to your Flowbook. Set `SHUNTER_REPOSITORY` only when using a private runner repository. The wrapper installs runner 0.3.0.1191, preserves Shunt's exit code, and publishes available reports even when the Flow fails.

```yaml
version: 1.0.{build}
image: Visual Studio 2022
build_script:
  - ps: |
      $ErrorActionPreference = 'Stop'
      New-Item -ItemType Directory -Force .shunter | Out-Null
      $version = '0.3.0.1191'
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

AppVeyor validation is documented as a wrapper template; `shunt ci-setup` does not generate an AppVeyor target. See [CI migration guidance](migrate-ci.md) for JUnit and declared artifact details.

## From flowbook to your first CI report

Choose the closest [migration gallery example](migration-examples/README.md), then copy its structure and style. Commit the Flowbook and its wrapper alongside the original CI configuration; keep the original in place while you compare results. Pin the runner to `0.3.0.1191` (or another published exact release), push a branch, and open the report at the provider location listed below. A migration is not finished until the wrapper exists alongside the original CI.

Generated wrapper files for each supported provider are available in [ci-examples](ci-examples/README.md).
