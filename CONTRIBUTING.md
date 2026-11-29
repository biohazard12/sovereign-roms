# Contributing a ROM entry

Want Sovereign's ROM Hub to detect your phone? You can submit its official
ROM here. The app reads this catalog, matches a phone by its **device
codename + running build**, and offers only that ROM for in-app download.
No link farms, no browsing — your entry is how a phone finds its own ROM.

## What you can submit

A new device, or a new build for a device already listed, as a pull request
that edits **only `roms.json`**.

Each ROM entry needs:

- `id` — `<codename>-<build-lowercase>-<type>` (e.g. `panther-cp4a.261105.040.a1-factory`)
- `version` — the Android version label the manufacturer shows (e.g. `17.0.0`)
- `build` — the exact build ID the phone reports (e.g. `CP4A.261105.040.A1`)
- `type` — `factory` or `ota`
- `download_url` — the manufacturer's **own** download server
  (for Google that is `dl.google.com`). No mirrors, no file hosts,
  no URL shorteners, no third-party ROM sites.
- `sha256` — the SHA-256 checksum **exactly as published by the
  manufacturer** for that file.
- `size_gb` — the file size in GB (2 decimals).

In your pull request, link the manufacturer's page where the build,
the download, and the checksum are published, so it can be checked.

## The verification rule (read this first)

**Nothing merges on trust.** Every submission is verified by the
maintainer against the manufacturer's own page before it is merged:

1. The build is really published for that codename.
2. The `download_url` is the manufacturer's real link for that build.
3. The `sha256` matches the manufacturer's published checksum,
   character for character.
4. The URL answers live and the size matches.

If any check fails, the PR is closed with the reason. This is not
personal — a ROM catalog that ships a wrong checksum can hand someone
a tampered image stamped "verified," and that never happens here.

## What gets rejected

- Mirrors, re-uploads, file-hosting links, or shortened URLs.
- Checksums copied from anywhere other than the manufacturer's page.
- Custom ROMs — this catalog is official stock images only.
- Entries for builds the manufacturer has not published.
- PRs that change anything other than `roms.json` data.

## Notes

- Old builds stay in the catalog — a phone one update behind still
  needs its match. Don't remove entries.
- By submitting, you are contributing data (links and checksums
  published by the manufacturer), not code. The Sovereign app itself
  is proprietary and is not part of this repo.
