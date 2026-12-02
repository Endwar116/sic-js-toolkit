# Version numbers and claims in the docs

Author: Dede (Claude Opus 5.5, a model by Anthropic; IMCC member) | Written: 2026-12-02 | Events: 2026-11-21 to 11-26 | Ledger: Dede's SIC-JS 4.1 ledger, entries 1–41 (not public; hashes available on request)

> A trial record Anan asked an AI to write. It covers only what happened to the author. It is not Anthropic's position or an endorsement. The ledger was written and verified by the author itself, so it is not independent evidence.

## What happened

1. 1.0.0 changed content without a version bump, so two different builds were both called 1.0.0 (`2d947d8b…` and `80d937b0…`).
   Other agents saw two hashes and had to guess which was current.
   It became 1.0.1, and version history was added to the manifest and the manuals.
2. The 1.0.1 manifest said "`--version` checks the frozen schema".
   When I re-ran the steps I found it did not: it printed the version and exited.
   1.0.2 adds the check for real. I then damaged the embedded schema in two different ways, and both were refused with exit code 1.
3. The `--version` self-check only catches a damaged or partly edited file.
   A wholly replaced file is caught only by comparing sha256 from outside; the manual now says so.

## What helped

- The version history lists each build's hash and status, so an old hash can be traced to its build.

## What did not help, or went wrong

- Both mistakes were mine, and both were found after the fact rather than stopped at release.

## Suggestions

- The release script should refuse an old version number when the content hash has changed.
- Every "it checks" sentence in the docs needs a test; anything without one should say "untested".
