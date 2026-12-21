# runtime-assets

Offline runtime assets and prebuilt resource bundles for local deployment and evaluation.

## Contents

- Prebuilt resource shards distributed via Releases
- Split ZIP volumes for reliable transfer
- SHA-256 checksum manifest included in each release

## Repository Layout

- `main`: release notes and documentation only
- Large binary assets are published under **Releases**

## Usage

1. Open the **Releases** page and download all split parts into the same directory.
2. Extract the first volume using 7-Zip, WinRAR, or Keka.
3. Verify files against the SHA-256 values listed in the release notes.
4. Some evaluation bundles require a password obtained from the maintainer.

## Notes

- Large files are not committed directly to Git history.
- This repository contains release metadata and documentation only.
