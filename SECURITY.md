# Security policy

## Scope

This policy covers the Shunter desktop application, standalone runner, GitHub Action and installers. User-authored Flowbooks are executable inputs and are out of scope as products; report a Shunter vulnerability if the product mishandles them in a way that creates a security issue.

## Reporting

Use [GitHub private vulnerability reporting](https://github.com/getshunter/shunter/security/advisories/new). Do not report security issues in public Issues or Discussions. Include the affected Shunter version, operating system, a minimal Flowbook or reproduction, and the impact you observed. Remove live credentials and private data before sending a reproduction.

We acknowledge reports and will provide updates as investigation proceeds; no fixed response time is promised.

We ask reporters to coordinate disclosure privately and allow time to investigate, prepare a fix and notify affected users before public disclosure.

## Supported versions

Only the latest release is supported. Releases are currently unsigned; verify downloads against their published SHA-256 sidecar before use. A checksum detects a difference from that sidecar but does not establish who built the archive.

## Verify runner checksums

Windows PowerShell: compute the downloaded ZIP hash and compare it with the first field in the matching `.sha256` file:

```powershell
(Get-FileHash .\shunt-<version>-windows-x64.zip -Algorithm SHA256).Hash.ToLower()
Get-Content .\shunt-<version>-windows-x64.zip.sha256
```

Linux, with the archive and sidecar in the current directory:

```sh
sha256sum -c shunt-<version>-linux-x64.tar.gz.sha256
```

Current packaging jobs do not emit desktop installer or AppImage sidecars; these checksum steps apply to runner archives.
