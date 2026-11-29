# Python migration sample

Provenance: original CI excerpt authored for this gallery; no upstream project code copied. The wrapper uses Python 3.11 and 3.12, installs Ruff and pytest, then calls lint and test stage Flows through the main Flow. Lint is a continued check failure and the test Flow publishes JUnit.

The local run was started from outside this folder. Lint continued after Ruff was unavailable, then the test task ran and failed because pytest is not installed on the validation machine; no tools were installed.
