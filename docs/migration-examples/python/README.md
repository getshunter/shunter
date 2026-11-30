# Python migration sample

Provenance: self-contained gallery example based on a Python CI workflow; no upstream project code is copied.

The companion GitHub Actions wrapper tests Python 3.11 and 3.12, installs Ruff and pytest, and invokes `python.flowbook`, which coordinates separate lint and test stage Flows from a short main Flow.

| Original CI step | Flowbook replacement |
| --- | --- |
| Checkout, Python matrix (`3.11`, `3.12`), and tool install | Remains in `shunter.yml`. |
| Lint (`ruff check`) | Separate `lint` stage Flow with `stop-on-failure: false` and `fail-run-on-failure: true` so test tasks still run. |
| Tests (`pytest --junitxml`) | Separate `test` stage Flow publishing JUnit XML under `.shunter/junit/`. |

This Flowbook is validated with `shunt validate`; running it end to end locally requires `ruff` and `pytest` on your machine.
