# Migration examples

Pick the closest example and copy its structure and style. Keep the companion CI wrapper beside your original CI configuration while comparing runs. Each example maps the original CI steps, notes what was verified locally, and includes the Flowbook and wrapper files inline.

| Project | Original CI | Language / build tool | Teaches | Local verification |
| --- | --- | --- | --- | --- |
| [TinyXML2](tinyxml2/) | GitHub Actions | C++ / CMake | Matrix, install, package tests | Verified in source checkout; gallery copy validated with `shunt validate` |
| [Casino](casino/) | Jenkins | C++ / CMake | Jenkins archive and fingerprint | Verified locally on Linux |
| [OpenColorIO](opencolorio/) | GitHub Actions | C++ / CMake | CTest JUnit and platform split | Verified in source checkout |
| [Godot](godot/) | GitHub Actions | C++ / SCons | Doctest JUnit and large matrix | Verified in source checkout |
| [curl](curl/) | AppVeyor and GitHub Actions | C / CMake | AppVeyor and Windows builds | Verified in source checkout |
| [Apache Arrow](arrow/) | GitHub Actions | C++ / CMake | `run-flow` composition, CTest, pytest JUnit | Verified in source checkout |
| [Python sample](python/) | GitHub Actions | Python / pytest and Ruff | Matrix, lint, pytest JUnit | Validated with `shunt validate` (Ruff/pytest run requires local Python tools) |
| [Node sample](node/) | GitHub Actions | JavaScript / Node test runner | Matrix, independent syntax checks, JUnit reporter | Verified locally on Node v24.16.0 (pass and deliberate lint failure) |
