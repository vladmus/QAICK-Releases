# QAICK Desktop 2.0.0

QAICK brings Studio, Runner and Mock Server together under one application name. Your Assistant conversation stays with you when you switch workspaces.

## What's new

- Ask the Local Assistant to guide you through a task or prepare changes for review. Choose Agentic or Human-like mode, with optional spoken English guidance from Kathleen.
- Start the Live QAICK Tutorial to build a Project step by step. Follow the highlighted controls, pause and resume, and learn how to reuse a published Operation in another Stream.
- Edit saved Action methods and URLs in Studio. Existing Stream steps keep their own settings and bindings. Studio distinguishes simulated Dry Run results from Live Run requests.
- Runner keeps its workspace visible before you load a Project. Review execution progress and inspect recorded results in History without repeating a run.

## Install or upgrade

Download one installer from [the release assets](https://github.com/vladmus/QAICK-Releases/releases/tag/v2.0.0) and compare its SHA-256 with [SHA256SUMS](https://github.com/vladmus/QAICK-Releases/releases/download/v2.0.0/SHA256SUMS). Save your work, back up Projects and Mock collections, and quit QAICK before upgrading. QAICK keeps the existing profile identity. Leave your data and settings in place.

- **Linux x64** — Install the DEB on Debian-based systems or mark the AppImage executable and open it. If FUSE is unavailable, use the AppImage option `--appimage-extract-and-run`.
- **Windows x64** — Run Setup. The installer is unsigned and SmartScreen may display a warning. If prompted, install the [Microsoft Visual C++ v14 x64 runtime](https://aka.ms/vc14/vc_redist.x64.exe) from Microsoft and retry.
- **macOS 13 or later on Apple silicon** — Open the DMG and drag QAICK Desktop.app to Applications. The app displays as QAICK. This build is ad-hoc signed and has no Developer ID signature or notarization. Gatekeeper may block launch. Keep operating-system protections enabled.

## Local Assistant setup

The installers include the inference runtime and English voice resources. Gemma 4 E2B model weights are separate. Use approved offline resources or choose Download and set up to fetch the model from Hugging Face. Setup verifies the resources before use. You can cancel setup and use the workspaces without the Assistant.

## Verification

All four installers passed package protection and checksum verification. The installed Linux DEB matched the release payload. Earlier native macOS checks covered the Assistant fixes. The final name update received package checks on macOS and Windows. Native launch on those final two builds was not repeated.

[License](https://github.com/vladmus/QAICK-Releases/blob/v2.0.0/EULA.md) · [Credits](https://github.com/vladmus/QAICK-Releases/blob/v2.0.0/CREDITS.md)
