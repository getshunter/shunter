# Casino number guessing game migration

Provenance: [jenkins-docs/casino-number-guessing-game](https://github.com/jenkins-docs/casino-number-guessing-game), pinned at `c5fab1400dd515c87c875c3e0f44f4d70af0be0a`; tutorial pipeline excerpt, MIT license. The excerpt is represented by the task sequence in `casino.flowbook` (configure, compile, smoke test, unit test, and package).

The comments immediately above `configure`, `compile`, `smoke-test`, `unit-tests`, and `package` name the matching Jenkins stages. The local Linux run described in the parent migration guide covers the original commands and a forced unit-test failure. The Jenkins wrapper has not been run on a live Jenkins instance.

Copy `casino.flowbook` and `Jenkinsfile.shunter` into the repository root and set the Jenkins Pipeline Script Path to `Jenkinsfile.shunter`. The HTML report is archived as a build artifact; the package is archived and fingerprinted after a successful Flowbook run.

Deliberate deviation: Shunter creates an isolated temporary build directory and writes the package into the checkout root, while preserving the commands and package member path.

The generated Jenkinsfile is the ready-to-copy Shunter wrapper. The existing Jenkinsfile.shunter additionally shows the original package archive and fingerprint stage; carry that stage over when using the generated file. Jenkins shows the HTML under archived artifacts (and the HTML Publisher page requires the plugin and approved CSP configuration).
