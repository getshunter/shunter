# Security policy

## Scope

This policy covers the Shunter desktop application, standalone runner, GitHub Action and installers. User-authored Flowbooks are executable inputs and are out of scope as products; report a Shunter vulnerability if the product mishandles them in a way that creates a security issue.

## Reporting

Use [GitHub private vulnerability reporting](https://github.com/getshunter/shunter/security/advisories/new). Do not report security issues in public Issues or Discussions. Include the affected Shunter version, operating system, a minimal Flowbook or reproduction, and the impact you observed. Remove live credentials and private data before sending a reproduction.

We acknowledge reports and will provide updates as investigation proceeds; no fixed response time is promised.

We ask reporters to coordinate disclosure privately and allow time to investigate, prepare a fix and notify affected users before public disclosure.

## Supported versions

Only the latest release is supported. Windows and Linux executables are not yet Authenticode/platform code-signed; verify downloads against `SHA256SUMS` (and its detached GPG signature `SHA256SUMS.asc` when present) or each file's individual `.sha256` sidecar before use.

## Verify release checksums and GPG signature

Every downloadable package (desktop installer, AppImage, standalone runner archive, and CycloneDX SBOM) has an individual `.sha256` sidecar and is listed in the consolidated `SHA256SUMS` file attached to the GitHub release.

When a release includes `SHA256SUMS.asc`, verify the signature against the Shunter release signing key (`SHUNTER-RELEASE-KEY.asc` in this repository, mirrored at `https://getshunter.github.io/release-key.asc` and `keys.openpgp.org`) before checking file hashes:

- **Key fingerprint:** `2F84 9EAA AD44 7AC4 7DE1 A36C 7D49 4130 F931 579F`

```sh
gpg --import SHUNTER-RELEASE-KEY.asc
gpg --verify SHA256SUMS.asc SHA256SUMS
sha256sum --ignore-missing -c SHA256SUMS
```

To verify an individual package against its `.sha256` sidecar:

Windows PowerShell (compare the computed hash with the first field in the matching `.sha256` file):

```powershell
(Get-FileHash .\shunt-<version>-windows-x64.zip -Algorithm SHA256).Hash.ToLower()
Get-Content .\shunt-<version>-windows-x64.zip.sha256
```

Linux, with the package and sidecar in the current directory:

```sh
sha256sum -c shunt-<version>-linux-x64.tar.gz.sha256
```
