# curl migration

Provenance: [curl](https://github.com/curl/curl/tree/25905f856dcd59b40439edd2463142e3da24e322/.github/flowbooks/windows-build.flowbook) at `25905f856dcd59b40439edd2463142e3da24e322`, CI excerpt `appveyor.yml`, license: curl license (MIT-like, project-specific permission wording; not called MIT). See `ci-excerpt.yml` for the selected CI shape.

| Original CI step | Flowbook replacement |
| --- | --- |
| AppVeyor worker/tool selection and CMake matrix | `appveyor.yml`; this wrapper selects a Visual Studio 2022 Windows worker. |
| Check MSVC, CMake, Ninja, Perl, OpenSSL | `check-tools` task. |
| Configure x64 Debug with Schannel | `configure` task, preserving CMake flags. |
| Build curl/libcurl and print version/TLS backend | `build` and `version` tasks. |
| Build test dependencies and run selected `test-ci` cases | `build-test-tools` and `test-ci` tasks with the original `TFLAGS`. |
| Release runner installation and report upload | `install-shunter.ps1` verifies the release zip SHA-256; AppVeyor uploads `.shunter/report.*` to the Artifacts tab. |

Local status: the demo migration was previously run in its source checkout; this curated copy has not yet been run in this gallery. `shunt validate` is pending the end-of-round validation.

Deliberate deviations: task labels use aligned comment tasks and generated task names. Copy the Flowbook and provider wrapper beside the original CI file; the HTML report is exposed through the provider artifact/report mechanism.

Commit the Flowbook and `appveyor.yml` alongside the existing CI configuration. The HTML report appears in AppVeyor build Artifacts tab under `Shunter reports`. The wrapper has been generated or assembled locally; no live CI run was performed.
The AppVeyor wrapper uses the checked-in `install-shunter.ps1`, which downloads the exact release archive and `.sha256` file, verifies SHA-256 and runner version, then runs the Flowbook.
