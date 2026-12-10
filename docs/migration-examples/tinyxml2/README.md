# TinyXML2 migration

Provenance: [tinyxml2](https://github.com/leethomason/tinyxml2) GitHub Actions workflow, pinned source revision is recorded in the upstream project; see `ci-excerpt.yml` for the relevant matrix and commands. The project is zlib licensed.

The original workflow matrix covers Windows and Ubuntu and CMake 3.15 and 3.x. The Flowbook separates the four build variants, installation, installed-tree inspection, and package tests into stage Flows, with a short `test` Flow coordinating them; the generated wrapper runs it on one Linux runner. The full original matrix is therefore preserved by `test-shunter.yml`, while `shunter.yml` is a generated single-runner starting point.

| Original CI step | Flowbook replacement |
| --- | --- |
| Checkout, MSVC setup, Ninja and CMake installation | Remains in the provider wrapper. |
| Static/shared Debug and Release configure, build, CTest | `static-dbg`, `shared-dbg`, `static-rel`, and `shared-rel`; each task is preceded by a comment naming the original configure/build/CTest step. |
| Install all variants and list install tree | `install` and `list-install` Flows. |
| Configure/build/test installed-package consumers | The `package-tests` Flow. |
| Windows/Ubuntu and CMake-version matrix | Remains in the original `test-shunter.yml`; generated wrapper is one Linux invocation. |

The upstream job uses checkout, MSVC setup on Windows, Ninja, CMake setup, and a matrix over operating system and CMake version. Those setup steps stay in CI. The Flowbook maps configure, build, CTest, install, and installed-package consumer checks. JUnit is not emitted by the original commands, so the example does not publish empty results.

Local status: the source demo was verified in its development checkout, and this gallery copy is validated with `shunt validate`. To use the generated wrapper, commit `tinyxml2.flowbook` and `shunter.yml` in the project root. The HTML report appears in the GitHub job summary link and `Shunter Report` artifact.

Deliberate deviation: the generated `shunter.yml` illustrates one Linux invocation; use the original `test-shunter.yml` matrix when retaining full cross-platform coverage.
