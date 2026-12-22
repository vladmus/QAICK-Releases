# QAICK Desktop 2.1.0

## Project compatibility

**QAICK Desktop 2.1.0 cannot open or migrate schema-12 Projects.** This includes Projects saved in that format by Desktop 2.0.1. If you depend on these Projects, keep using a compatible version. Back up your original files before upgrading. Changing the schema number by hand does not convert a Project.

Desktop 2.1.0 saves Projects in schema 13. Work on copies when opening older supported Projects because Studio saves changes to the selected file.

## What changed

- Studio can use CSV rows and JSON arrays as data sources. For Each can run Steps for each item, including nested collections.
- HTTP Actions support multipart uploads, binary request bodies and downloaded File outputs that later Steps can reuse in the same Run.
- Runner adds configurable History retention and Run timeouts, plus more detail for repeated Steps, requests and attempts.
- Mock Server supports multipart matching and configurable request, response and rule limits.

## Install or upgrade

Save your work, fully quit QAICK and compare your download with SHA256SUMS before installing.

- **Linux x64** — Install the DEB on Debian-based systems or make the AppImage executable and open it. Where FUSE is unavailable, use `--appimage-extract-and-run`.
- **Windows x64** — Run Setup. Windows may warn about the unsigned installer. If prompted, install [Microsoft Visual C++ v14 x64](https://aka.ms/vc14/vc_redist.x64.exe) separately and retry detection.
- **Apple silicon, macOS 13 or later** — Open the DMG and drag QAICK Desktop.app into Applications. The app displays as QAICK. It has an ad-hoc signature, no Developer ID signature and no notarization. Gatekeeper may block opening it.

The Local Assistant runtime and English Kathleen voice resources are included. Gemma 4 E2B weights are separate. Choose approved offline resources or **Download and set up** from Hugging Face. QAICK verifies resources before use. You can cancel setup and continue using the workspaces.

## Verification

All four installers passed package checks. The Linux DEB upgrade and local Mock Server startup were verified on Linux. Package checks alone do not establish native Windows or macOS compatibility.
