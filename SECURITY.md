# Security Policy

## Supported Versions

Security updates, fixes, and integrity manifests (`CHECKSUMS.txt`) are provided
for the latest official public release of **Windows AD Remote Administration
Control Center (WADRACC)** and its bundled companion tools (`ADRC_IdleAgent`,
`ADRC_MonitorCoordinator`, and `ADRC_DiskScanner`).

| Version | Supported |
| ------- | ------------------ |
| Latest Public Release (`v3.1.x+`) | :white_check_mark: |
| Older Releases (`< v3.1.0`) | :x: |

## Verifying Official Releases

* **Official Source Only:** Always download WADRACC strictly from the
  [official GitHub Releases](https://github.com/SuperUser-exe/Windows-Active-Directory-Remote-Administration-Control-Center/releases)
  page. Never trust third-party mirrors or re-hosted binaries.
* **SHA-256 Integrity Check:** Verify every downloaded release archive and
  executable against the official SHA-256 hashes published in `CHECKSUMS.txt`.
* **SmartScreen Notice:** Public builds are currently distributed as unsigned
  freeware executables. Always verify the SHA-256 checksum before launching via
  `Run_AD_Remote_Control.bat` or clicking **More info -> Run anyway**.

## Reporting a Vulnerability

**Please do NOT report security vulnerabilities in public GitHub Issues or Discussions.**

If you discover a security vulnerability, privilege issue, or integrity concern,
please report it privately through one of the following channels:

1. **GitHub Private Vulnerability Reporting:** Submit a private report via the
   repository's **Security -> Advisories -> Report a vulnerability** page:
   https://github.com/SuperUser-exe/Windows-Active-Directory-Remote-Administration-Control-Center/security/advisories/new
2. **Direct Private Contact:** Message the maintainer directly on
   [LinkedIn](https://www.linkedin.com/in/askaralimattummal/).

### What to Include in Your Report

* WADRACC version and companion tool version (if applicable)
* Windows client/server OS and Active Directory environment details
* Clear reproduction steps or a concise proof-of-concept description
* Potential impact on domain infrastructure, endpoints, or operator workstations

### Response & Disclosure Process

* **Acknowledgment:** You can expect an initial acknowledgment within **72 hours**.
* **Investigation & Updates:** Accepted reports are prioritized for remediation
  and validated before release, with status updates shared privately during triage.
* **Declined / Out-of-Scope Reports:** If a report is out of scope or expected
  behavior by design (for example, authorized Domain Admin operations over native
  Windows protocols), we will explain the reasoning clearly.
* **Coordinated Disclosure:** Please allow time for a patched public release and
  updated `CHECKSUMS.txt` before publishing technical details.

## Authorized Use Scope

WADRACC is designed strictly for authorized IT systems administrators managing
domain-joined Windows infrastructure. Please review `LICENSE` for full legal
terms and ethical use requirements.
