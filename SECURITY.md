# Security policy

## Reporting a vulnerability

Report security issues privately to **argusapp@proton.me**. Do not open a
public GitHub issue for an unpatched vulnerability.

Include the installed Argus version (`Settings` → `Status`), Android version and
device model, and clear steps to reproduce the issue. No PGP key is required.

## Response timeline

- **Acknowledgement:** within 72 hours.
- **Initial assessment:** within 7 days, with a fix or mitigation plan if
  confirmed.

Because this public repository distributes signed release packages and user guides
while application source code remains private and confidential, fixes ship as
signed APK updates on [Releases](https://github.com/0xargusapp/Argus-TV/releases)
once verified.

## Scope

### In scope

- The official Argus Android application distributed from this repository.
- The Argus companion web portal ([argus-alpha-dusky.vercel.app](https://argus-alpha-dusky.vercel.app)).
- Account authentication, session handling, and download integrity.

### Out of scope

- Third-party applications or content providers.
- Social engineering or physical access to an already unlocked device.
- Volumetric denial-of-service against GitHub or web hosting infrastructure.

## Verifying official releases

Official APKs are signed with the same Argus release key across versions so
updates verify cleanly over earlier installs. Check the SHA-256 digest before
installing by comparing `sha256sum argus.apk` against `argus.apk.sha256` on the
[latest release](https://github.com/0xargusapp/Argus-TV/releases/latest) or at
[argus-alpha-dusky.vercel.app/download](https://argus-alpha-dusky.vercel.app/download).
