# Migration examples

Pick the closest example and copy its structure and style. Keep the wrapper beside the original CI configuration while comparing runs. Each folder README maps the CI steps, records local validation status, and explains how to expose the HTML report.

| Project | Original CI | Language / build tool | Teaches | Run locally? |
| --- | --- | --- | --- | --- |
| [TinyXML2](tinyxml2/) | GitHub Actions | C++ / CMake | Matrix, install, package tests | Source run described; gallery copy pending validation |
| [Casino](casino/) | Jenkins | C++ / CMake | Jenkins archive and fingerprint | Yes, as described in entry docs |
| [OpenColorIO](opencolorio/) | GitHub Actions | C++ / CMake | CTest JUnit and platform split | Source checkout only |
| [Godot](godot/) | GitHub Actions | C++ / SCons | Doctest JUnit and large matrix | Source checkout only |
| [curl](curl/) | AppVeyor and GitHub Actions | C / CMake | AppVeyor and Windows builds | Source checkout only |
| [Apache Arrow](arrow/) | GitHub Actions | C++ / CMake | run-flow composition, CTest, pytest JUnit | Source checkout only |
| [Python sample](python/) | GitHub Actions | Python / pytest and Ruff | Matrix, lint, pytest JUnit | Not run; Ruff and pytest unavailable locally |
| [Node sample](node/) | GitHub Actions | JavaScript / Node test runner | Matrix, independent syntax checks, JUnit reporter | Yes, Node v24.16.0; pass and deliberate lint failure |

The Python and Node starter migrations are being added as self-contained runnable projects.
