# Node migration sample

Provenance: original gallery example based on a short Node CI pattern; no upstream project code is copied.

The wrapper tests Node 22 and 24. Run counts should match the JUnit testcase elements; Node's terminal total can differ because parent tests with subtests are emitted as suites. A local run from outside this folder passed all seven tasks, with one case in both JSON and JUnit.
