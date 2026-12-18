# QAICK Desktop 2.0.1

This maintenance update fixes how Studio selects HTTP response fields, how Runner reads them and when Studio allows Streams to be reordered.

## What changed

- Studio now distinguishes a JSON key containing a dot from a nested property. For example, in `{"payment.id":7,"payment":{"id":42}}`, select `$["payment.id"]` for 7 or `$.payment.id` for 42.
- For a response that starts with an array, Inspect example and Send both produce usable mappings. Runner accepts both `[0].id` and `$[0].id`.
- Studio keeps a JSON-looking `text/plain` response available as whole-body text. It offers JSON members when the HTTP response is parsed as JSON.
- Studio recognizes `payment.id` and `$.payment.id` as the same nested field, preserves its output name and type, and still warns when a field is missing.
- In Projects migrated from schema 10, Studio can now reorder unrelated Streams when the original local producer and consumer remain in place and their binding can be verified.

## Existing Projects

Older dotted mappings keep their nested meaning. If you intended a literal key containing a dot, select the quoted key explicitly in Outputs and save the change. Use 2.0.1 or later wherever the new quoted mapping is read.

## Local Assistant guidance

The Local Assistant has updated guidance on HTTP response fields, output mappings and Web binding. Existing dotted paths keep their nested meaning. In Studio, you create response mappings in Outputs. The Assistant can help bind an existing eligible output. For Web binding, the browser sends numbered binding instructions to the planner and keeps the actual application references locally. The Assistant may need a follow-up question to explain this distinction.

## Install or upgrade

Save your work, fully quit QAICK and compare your download with SHA256SUMS before installing.

- **Linux x64** — Install the DEB on Debian-based systems or make the AppImage executable and open it. Where FUSE is unavailable, use `--appimage-extract-and-run`.
- **Windows x64** — Run Setup. Windows may warn about the unsigned installer. If prompted, install [Microsoft Visual C++ v14 x64](https://aka.ms/vc14/vc_redist.x64.exe) separately and retry detection.
- **Apple silicon, macOS 13 or later** — Open the DMG and drag QAICK Desktop.app into Applications. The app displays as QAICK. It has an ad-hoc signature, no Developer ID signature and no notarization. Gatekeeper may block opening it.

The Local Assistant runtime and English Kathleen voice resources are included. Gemma 4 E2B weights are separate. Choose approved offline resources or **Download and set up** from Hugging Face. QAICK verifies resources before use. You can cancel setup and continue using the workspaces.
