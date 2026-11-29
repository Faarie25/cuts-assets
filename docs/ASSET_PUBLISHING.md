# Asset Publishing Guide

This document defines the publishing workflow for the official Cuts by FOR audio library.

## 1. Asset Requirements

Every asset must:

- Have a unique, permanent ID.
- Use a descriptive filename.
- Include accurate duration and file size.
- Include a valid SHA-256 checksum.
- Include licensing information.
- Be reviewed before publication.

## 2. Supported Licenses

The current application catalogue accepts:

- CC0
- CC0-1.0

Do not publish assets with other licenses until application support has been reviewed.

## 3. Asset Categories

Use one of these catalogue categories:

- `Music`
- `Whoosh`
- `Impact`
- `Riser`
- `Ambience`

In the application, `Music` will appear under Music. The remaining categories will appear under Sound Effects.

## 4. Manifest Format

Each asset entry must follow this structure:

```json
{
  "id": "example-track",
  "name": "Example Track",
  "category": "Music",
  "file": "example-track.wav",
  "duration": 120,
  "bytes": 19200000,
  "license": "CC0-1.0",
  "source": "Original",
  "author": "Cuts by FOR",
  "sha256": "REPLACE_WITH_64_CHARACTER_SHA256"
}
```

The checksum must match the exact published audio file.

## 5. Publishing Workflow

1. Review and approve the audio asset.
2. Verify its licensing.
3. Calculate its SHA-256 checksum.
4. Upload the audio file to a GitHub Release.
5. Update `manifest.json` with its metadata.
6. Validate the manifest and download URL.
7. Publish the updated catalogue.

## 6. Important Rules

- Never reuse an asset ID for a different audio file.
- Never change a published file without updating its checksum and versioning strategy.
- Do not remove assets that may still be referenced by existing projects without a migration plan.
- Keep audio files separate from the application source code.
- Preserve previously published assets whenever possible.
