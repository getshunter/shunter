# Node migration sample

Provenance: self-contained gallery example based on a short Node CI pattern; no upstream project code is copied.

The companion GitHub Actions wrapper tests Node 22 and 24 and calls `node.flowbook`, which runs independent syntax checks alongside the Node test runner and publishes JUnit results.

| Original CI step | Flowbook replacement |
| --- | --- |
| Checkout and Node version matrix (`22`, `24`) | Remains in `shunter.yml`. |
| Syntax check (`node --check`) | Dedicated check task with `stop-on-failure: false` and `fail-run-on-failure: true`. |
| Unit tests (`node --test`) with JUnit XML | Dedicated test task with JUnit artifact attached under `properties.artifacts`. |

Run counts should match the JUnit `<testcase>` elements; Node's terminal total can differ because parent tests with subtests are emitted as `<testsuite>` elements. A local run passed all seven tasks, with one test case recorded in both JSON and JUnit.
