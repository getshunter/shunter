# OpenColorIO migration

Provenance: [OpenColorIO](https://github.com/AcademySoftwareFoundation/OpenColorIO/tree/5ae2aa1e2c6cdfed5a19ba3378fc3ba96df12447/share/ci/flowbooks/linux-build.flowbook) at `5ae2aa1e2c6cdfed5a19ba3378fc3ba96df12447`, source `share/ci/flowbooks/linux-build.flowbook`, license: BSD-3-Clause. See `ci-excerpt.yml` for the selected CI shape.

| Original CI step | Flowbook replacement |
| --- | --- |
| Checkout and runner setup | Remains in the provider wrapper |
| Linux matrix configure, build, install, and CTest | One `main` Flow; each wrapper matrix cell passes its `BuildVariant`, and JUnit remains attached to the CTest task |
| macOS Intel, macOS Arm, and Windows jobs | Stay as separate provider jobs; this entry demonstrates the Linux job family |
| Platform matrix | Remains in the provider wrapper |

Local status: `shunt validate opencolorio.flowbook` passed after consolidation. The Flowbook was not run locally, and no live CI run was performed.

Deliberate deviations: task labels use aligned comment tasks and generated task names. Copy the Flowbook and provider wrapper beside the original CI file; the HTML report is exposed through the provider artifact/report mechanism.

Commit the Flowbook and `shunter.yml` alongside the existing CI configuration. The original CI splits Linux variants, macOS Intel, macOS Arm, and Windows into separate jobs. The wrapper keeps Linux variant values in its matrix and sends each one to the same Flowbook Flow; keep the other platform jobs in GitHub Actions. The HTML report appears in GitHub `Shunter Report` artifact and job summary. The wrapper has been generated or assembled locally; no live CI run was performed.
