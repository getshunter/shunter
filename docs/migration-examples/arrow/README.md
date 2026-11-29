# apache/arrow migration

Provenance: [apache/arrow](https://github.com/apache/arrow/tree/aea1a8bd0c8de8da0c864dad53af589e93abec6b/ci/flowbooks/linux-build.flowbook) at `aea1a8bd0c8de8da0c864dad53af589e93abec6b`, source `ci/flowbooks/linux-build.flowbook`, license: Apache-2.0. See `ci-excerpt.yml` for the selected CI shape.

| Original CI step | Flowbook replacement |
| --- | --- |
| Checkout and Archery/Docker preparation | `prepare-archery` Flow and provider checkout; Docker remains on the CI runner. |
| AMD64 C++ build and CTest | `cpp-linux` Flow calls the shared Linux build Flow and retains `ARROW_CTEST_OUTPUT_JUNIT`. |
| PyArrow build and pytest | `pyarrow-linux` Flow retains the upstream Docker invocation and JUnit output path. |
| Cross-language source preparation and integration job | `linux-integration.flowbook` plus `run-flow` calls back into the Linux build Flowbook; its source-preparation Flow delegates the six language checkouts to separate stage Flows. |
| Runner and job allocation | Remains in GitHub Actions; the generated gallery wrapper composes the two representative Linux build Flows. |

Local status: the demo migration was previously run in its source checkout; this curated copy has not yet been run in this gallery. `shunt validate` is pending the end-of-round validation.

Deliberate deviations: task labels use aligned comment tasks and generated task names. Copy the Flowbook and provider wrapper beside the original CI file; the HTML report is exposed through the provider artifact/report mechanism.

Commit the Flowbook and `shunter.yml` alongside the existing CI configuration. The HTML report appears in GitHub `Shunter Report` artifact and job summary. The wrapper has been generated or assembled locally; no live CI run was performed.
