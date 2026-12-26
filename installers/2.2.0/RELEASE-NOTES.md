# QAICK Desktop 2.2.0

## What changed

- Author HTTP requests with an XML body and extract named outputs with XPath. Repeated matches can feed a For Each.
- Use GraphQL queries and mutations over HTTP POST. Choose an operation and bind its variables. Schema import is optional. Retrieving a schema from an endpoint uses your current headers and asks for confirmation.
- Follow the current Action and the remaining planned rows in Runner. Reopen the stored result in History to inspect its hierarchy and individual repeated invocations.
- The Desktop tutorial guides you through starting Runner, pausing at a breakpoint, resuming and inspecting the recorded result.

## Project and execution compatibility

QAICK Desktop 2.2.0 saves Projects in schema 13. It cannot open or migrate a schema-12 Project, including a Project saved in that format with Desktop 2.0.1. Keep a compatible Desktop version to work with those files. Back up Projects before upgrading and use a copy when evaluating an upgrade. Studio saves changes to the selected file.

Execution packages and recordings use a separate format. Desktop 2.2.0 accepts Execution v9. Execution v7 and v8 packages and recordings are unsupported. Keep the compatible version for older execution data. Changing a version number by hand does not convert either format.

## Install or upgrade

Save your work, fully quit QAICK and compare your download with SHA256SUMS before installing.

- **Linux x64** — Install the DEB on Debian-based systems or make the AppImage executable and open it. Where FUSE is unavailable, use `--appimage-extract-and-run`.
- **Windows x64** — Run Setup. Windows may warn about the unsigned installer. If prompted, install [Microsoft Visual C++ v14 x64](https://aka.ms/vc14/vc_redist.x64.exe) separately and retry detection.
- **Apple silicon, macOS 13 or later** — Open the DMG and drag QAICK Desktop.app into Applications. The app displays as QAICK. It has an ad-hoc signature, no Developer ID signature and no notarization. Gatekeeper may block opening it.

The Local Assistant runtime and English Kathleen voice resources are included. Gemma 4 E2B weights are separate. Choose approved offline resources or **Download and set up** from Hugging Face. QAICK verifies resources before use. You can cancel setup and continue using the workspaces.

On Debian or Linux Mint, run `sudo apt install ./qaick-desktop_2.2.0_amd64.deb`, then launch QAICK from the applications menu. For AppImage use `chmod +x QAICK-Desktop-2.2.0-Linux-x64.AppImage` and launch the file. On Windows, launch QAICK from Start after Setup completes. On macOS, open the installed application from Applications. Keep operating-system security protections enabled.

## Further information

See the [installer checksums](https://github.com/vladmus/QAICK-Releases/releases/download/v2.2.0/SHA256SUMS), [license and credits](https://github.com/vladmus/QAICK-Releases/tree/v2.2.0), [third-party notices](https://github.com/vladmus/QAICK-Releases/blob/v2.2.0/installers/2.2.0/THIRD-PARTY-NOTICES.md) and [previous release](https://github.com/vladmus/QAICK-Releases/releases/tag/v2.1.0).
