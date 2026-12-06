# QAICK Desktop 1.1.3

QAICK Desktop 1.1.3 improves startup feedback, graphical Operation authoring and Mock Server rule editing.

## Changes

- Startup displays the installed Desktop version with a subtle light moving around the QAICK logo and initialization text. The separate circular spinner has been removed. The splash remains visible for at least three seconds; initialization continues concurrently and longer initialization is allowed to finish.
- Graphical Operation construction supports validating connections and completing an Operation through the existing interface.
- Saving steps as an Operation preserves downstream bindings, including references inside Control Blocks.
- Mock rules preserve the original request's HTTP or HTTPS protocol when saved. Selecting a saved rule after reopening a collection restores its recorded protocol. Local Mock Server transport remains HTTP.

## Components

Desktop 1.1.3 includes Studio 0.13.5, Runner 0.32.49, Mock Server 0.8.8 and API Extractor 0.6.0. Contract 0.7.7, Runtime 0.4.17, Executor 0.4.15 and HTTP Executor 0.2.31 remain unchanged. These are included components, not separate downloads required to use Desktop.

## Downloads and installation

Download the Linux x64 AppImage or DEB, Windows x64 Setup, or macOS ARM64 DMG from [the official release](https://github.com/vladmus/QAICK-Releases/releases/tag/v1.1.3). Compare the installer with [SHA256SUMS](https://github.com/vladmus/QAICK-Releases/releases/download/v1.1.3/SHA256SUMS) before installing. macOS requires Apple Silicon and macOS 13 or later.

Save your work and fully quit QAICK before replacing an installation. Existing Projects and the application profile are preserved. Do not run two versions against the same profile.

Windows Setup is unsigned. The macOS build is ad-hoc signed, not Developer ID signed or notarized. Windows SmartScreen or macOS Gatekeeper may require a user-initiated exception. Never disable operating-system security protections globally.

## Verification scope

All four installers passed the existing protected-package checks and exact-file checksum verification. Linux AppImage startup and the refined splash were observed in the native application. The Linux DEB's extracted executable also started normally with a temporary profile; this does not establish installation or upgrade acceptance. Windows/macOS native startup was not repeated for this refinement. Prior applicable verification evidence is retained; this is not a new full regression or security assessment.

This release does not distribute a standalone Local AI Agent or change the website Agent's model. Product source, internal build/publication tools and private verification evidence remain private. GitHub's automatic Source code ZIP/TAR links contain only this public distribution repository's documents, checksums and installer manifests.
