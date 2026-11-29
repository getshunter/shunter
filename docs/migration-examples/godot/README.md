# godotengine/godot migration

Provenance: [godotengine/godot](https://github.com/godotengine/godot/tree/f9d4a5c6b0d01a6da0f9373e5e371f2eda0fbfd8/.github/flowbooks/windows-build.flowbook) at `f9d4a5c6b0d01a6da0f9373e5e371f2eda0fbfd8`, CI excerpt `.github/workflows/windows_builds.yml`, license: MIT. See `ci-excerpt.yml` for the selected CI shape.

| Original CI step | Flowbook replacement |
| --- | --- |
| Checkout, cache restore, Python/SCons setup, and optional Windows SDK setup | Provider steps plus `tool-setup`; `msvc-editor` calls the setup Flow before the build, test, and archive stages. |
| Windows editor SCons build | `editor-build` Flow with the original SCons flags. |
| Editor version and help smoke checks | `editor-build` Flow smoke checks. |
| Editor doctest invocation and JUnit output | `editor-tests` Flow writes `godot-tests.xml` and publishes it as JUnit. |
| Archive the built editor files | `archive-editor` Flow. |
| Editor/compiler matrix | Remains in GitHub Actions; this focused example selects the x64 MSVC editor. |

Local status: the demo migration was previously run in its source checkout; this curated copy has not yet been run in this gallery. `shunt validate` is pending the end-of-round validation.

Deliberate deviations: task labels use aligned comment tasks and generated task names. Copy the Flowbook and provider wrapper beside the original CI file; the HTML report is exposed through the provider artifact/report mechanism.

Commit the Flowbook and `shunter.yml` alongside the existing CI configuration. The HTML report appears in GitHub `Shunter Report` artifact and job summary. The wrapper has been generated or assembled locally; no live CI run was performed.
