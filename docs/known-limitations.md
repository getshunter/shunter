# Known limitations

## Platforms and packaging

- **Platform support:** The desktop app and standalone runner are provided for Windows x64 and Linux x64. There is no macOS build. Release validation targets Windows Server 2022 and Ubuntu 24.04 or newer.
- **Linux desktop requirements:** The AppImage is built on Ubuntu 24.04; its exact minimum glibc version has not been measured. The standalone Linux runner supports Ubuntu 24.04 or newer (glibc 2.38 or newer) on x86-64; Alpine/musl and ARM packages are not provided.
- **Unsigned binaries:** Current releases are unsigned, so Windows SmartScreen may warn and managed devices may block installation. Use **More info** → **Run anyway** only if you trust the release. Every downloadable package has a SHA-256 sidecar, but checksums do not authenticate the publisher.
- **No license file:** The current desktop release has no license file or license reminder. Personal, open-source, and evaluation use are free; commercial desktop use is through pilots.

## Execution and debugging

- **Pre-1.0 format:** The Flowbook format may change between 0.x releases. Check the release notes before upgrading a project.
- **Workflow permissions:** Shunter does not sandbox commands or scripts. A Flowbook runs with the current user's or CI agent's normal file, process, and network permissions.
- **No CI attach or relay:** Runner pause flags work headlessly in CI, but the job only prints a pause notice and waits until timeout or cancellation. Workaround: use CI logs and artifacts; desktop attach is planned for later.
- **Parallel limits:** `max-parallel` accepts `0` through `64` (`0` uses the available CPU count). Children must be leaf tasks marked safe for `parallel` (plus presentational `comment` tasks): no built-in Python worker, structural/control-flow children, nested `parallel`, output variables, or artifact declarations. Breakpoints inside `parallel` are ignored; pause at the `parallel` header or run a child directly to debug it.

## CI providers

- **Provider validation:** GitHub Actions (including the public Action), GitLab CI, Azure Pipelines, and Jenkins have live Windows and Linux integration and generated-wrapper validation in dedicated test repositories (Jenkins is validated against a local Docker controller with the HTML Publisher and JUnit plugins; self-hosted plugin versions and CSP settings can still vary). Bamboo has local generation and runner smoke checks only. Validate generated wrappers in a disposable project before relying on them.
- **Jenkins HTML viewing:** Depends on the HTML Publisher plugin and compatible Content Security Policy settings. Use the downloaded HTML report if Jenkins blocks inline report resources.
