# QAICK Desktop — Releases

Official distribution repository for **QAICK Desktop**, a freeware API automation application by Zerohead One Inc.

**QAICK Desktop 2.2.0** brings Studio, Runner and Mock Server together in one application. The verified installer checksums are preserved in [installers/2.2.0](installers/2.2.0/).

Download the official [v2.2.0 GitHub release](https://github.com/vladmus/QAICK-Releases/releases/tag/v2.2.0).

## Desktop 2.2.0

Author XML/XPath and GraphQL HTTP Actions and inspect hierarchical Runner results. Before upgrading, check [Project and execution compatibility](installers/2.2.0/RELEASE-NOTES.md#project-and-execution-compatibility).

The Local Assistant follows you across workspaces. Ask for help, review changes in the app or start the Live QAICK Tutorial. Optional English voice guidance uses Kathleen. See the [2.2.0 release notes](installers/2.2.0/RELEASE-NOTES.md) for setup and installation details.

## Earlier 1.0.4 changes

Script Actions have a configurable timeout with a 60-second default. Production installers include mandatory code protection and exact-hash artifact verification. Windows upgrades preserve the previous installation during migration. A second launch focuses the existing Studio main window while preserving detached windows and current work. See [1.0.4 release notes](installers/1.0.4/RELEASE-NOTES.md).

## What QAICK does

- **Studio:** Create and edit API Actions, Operations and Streams, with explicit input/output bindings.
- **Runner:** Execute workflows, inspect recorded request/response evidence and review History.
- **Mock Server:** Configure local HTTP mock rules and responses, including optional Studio/Runner routing.

Switch workspaces using the navigation bar. The Assistant keeps your conversation open as you move between them.

QAICK provides **API workflow automation and execution evidence**. Execution outcomes are not test pass/fail verdicts; Analyzer remains a future component. QAICK does not provide browser UI automation.

## Downloads

The verified Desktop **2.2.0** installer filenames are listed below. Installer binaries are kept outside Git history for distribution through [GitHub Releases](https://github.com/vladmus/QAICK-Releases/releases). Get the 2.2.0 installers from the [v2.2.0 release](https://github.com/vladmus/QAICK-Releases/releases/tag/v2.2.0).

| Operating system | Installer |
| --- | --- |
| macOS 13+ on Apple Silicon | `QAICK-Desktop-2.2.0-macOS-arm64.dmg` |
| Windows x64 | `QAICK-Desktop-2.2.0-Windows-x64-Setup.exe` |
| Linux x64 — AppImage | `QAICK-Desktop-2.2.0-Linux-x64.AppImage` |
| Linux x64 — Debian package | `qaick-desktop_2.2.0_amd64.deb` |

Check the installer against [2.2.0 SHA256SUMS](installers/2.2.0/SHA256SUMS) before installation. Save your work and close QAICK before replacing an installation.

The macOS application is ad-hoc signed without Developer ID or notarization. Windows Setup is unsigned. Gatekeeper or SmartScreen may warn or block installation. Keep operating-system protections enabled.

## Software license

QAICK Desktop is **proprietary freeware**. Personal, educational and commercial use is permitted under the [QAICK Desktop End-User License Agreement](EULA.md). The Software is licensed, not sold; ownership of its proprietary source code is not transferred to users.

## Credits

[QAICK Desktop Credits](CREDITS.md) and [bundled third-party notices](installers/2.2.0/THIRD-PARTY-NOTICES.md).

## Security and privacy

Read the [Security & Privacy disclosure](SECURITY-AND-PRIVACY.md) for the existing assessments, dictionary-download correction, IPv6 investigation and exact verification scope. These historical findings are not a new security assessment of 2.2.0.

Recording and execution evidence can contain credentials and sensitive request/response values. Review collections, Projects and exported results before sharing them.

## Release status

All four Desktop 2.2.0 installers passed package protection checks. The installers include the local inference runtime and English voice resources. Assistant setup lets you choose existing model resources, download Gemma from Hugging Face or cancel.

This repository tracks release documents and checksums, **not** installer binaries or QAICK's private product source. Historical documents and checksums remain available; previous unprotected releases and installer downloads have been withdrawn.

## Feedback

Please use the product website at https://zerohead-one.com/ for contact and product information. Do not post credentials, authorization headers, cookies, private API responses, or proprietary Project data in public issue reports.

© 2026 Zerohead One Inc.

## Production protection and verification

The release documents and [SHA256SUMS](installers/2.2.0/SHA256SUMS) identify the exact distributed installers. Mandatory artifact protection verification precedes publication. Future release publication continues to require OWNER authorization.

[Previous Desktop release, 2.1.0](https://github.com/vladmus/QAICK-Releases/releases/tag/v2.1.0).
