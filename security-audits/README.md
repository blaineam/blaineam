# Security audits

AI-assisted security audits of my public, actively maintained, non-fork repositories. Each repo has its
own `SECURITY-AUDIT.md` with the findings table, accepted risks and an audit history. The method is
[AUDIT-PROMPT.md](AUDIT-PROMPT.md): a checklist plus a fix-until-clean loop that any LLM agent can
pick up and re-run (it reads the previous stamp and focuses on commits since).

## Run 1: 2026-12-09

Every repo below was audited, fixed and pushed on this date, then re-checked in CI on 2026-12-10.
"Owner action pending" means a decision that is mine to make (and is tracked privately), not an
unaddressed finding. No leaked live secrets were found in any tree or git history.

| Repo | Passes | Status | Highest severity fixed |
|---|---|---|---|
| [Haven](https://github.com/blaineam/Haven) | 2 | owner action pending | High (media-ref traversal, relay no-logs breakage, sibling relay overwrite, serde_json) |
| [Blip](https://github.com/blaineam/Blip) | 2 + CI follow-up | clean, accepted risks | Medium (helper TOTP per-install key, serde_json); iOS ATS tightened 2026-12-13 |
| [Scripture-Alone](https://github.com/blaineam/Scripture-Alone) | 2 | clean, accepted risks | Low |
| [SnapEye](https://github.com/blaineam/SnapEye) | 2 | clean, accepted risks | Medium (serde_json) |
| [Glint](https://github.com/blaineam/Glint) | 2 | clean, accepted risks | Low |
| [Ark](https://github.com/blaineam/Ark) | 2 | clean, accepted risks | Medium (serde_json) |
| [Shoutfetti](https://github.com/blaineam/Shoutfetti) | 2 | clean, accepted risks | Low |
| [Lightpost](https://github.com/blaineam/Lightpost) | 2 | clean, accepted risks | Low (symlink escape) |
| [Afterglow](https://github.com/blaineam/Afterglow) | 2 | clean, accepted risks | Medium (login host spoofing) |
| [Parlor](https://github.com/blaineam/Parlor) | 2 | clean, accepted risks | Medium (serde_json, Argon2 params unbounded) |
| [KeyStone](https://github.com/blaineam/KeyStone) | 2 | clean, accepted risks | Low |
| [Monkr](https://github.com/blaineam/Monkr) | 2 | clean | Low |
| [Blade](https://github.com/blaineam/Blade) | 1 | clean | none |
| [topo](https://github.com/blaineam/topo) | 2 | clean | Low |
| [blaineam.github.io](https://github.com/blaineam/blaineam.github.io) | 2 | clean | Low |
| [stat](https://github.com/blaineam/stat) | 1 | clean | none |
| [ruffle-me](https://github.com/blaineam/ruffle-me) | 2 | clean | Medium (Ruffle without SRI) |
| [shopify-ultimate-component](https://github.com/blaineam/shopify-ultimate-component) | 1 | clean | none |
| [Shepherd](https://github.com/blaineam/Shepherd) | 2 | clean, accepted risks | Low |
| [CalypsDoH](https://github.com/blaineam/CalypsDoH) | 3 | clean (2026-12-12) | Medium (installer command injection, unverified installer binaries) |
| [enter-space-light](https://github.com/blaineam/enter-space-light) | 2 | clean, accepted risks | Medium (restore path traversal) |
| [Lathe](https://github.com/blaineam/Lathe) | 2 | clean, accepted risks | Medium (download name traversal) |
| [cyclone](https://github.com/blaineam/cyclone) | 2 | clean, accepted risks | Medium (unverified rclone download) |
| [homebrew-tap](https://github.com/blaineam/homebrew-tap) | 1 | clean | none |
| [AstroSynth](https://github.com/blaineam/AstroSynth) | 2 | clean | Low |
| [MediaStream](https://github.com/blaineam/MediaStream) | 2 | clean, accepted risks | Low |
| [MillerKit](https://github.com/blaineam/MillerKit) | 2 | clean | Low |
| [Tessera](https://github.com/blaineam/Tessera) | 2 | fixed and deployed 2026-12-12 | Medium (activation HMAC did not bind license_id) |
| [Tom](https://github.com/blaineam/Tom) | 2 | clean | Medium (compose server traversal) |
| [ari-media-models](https://github.com/blaineam/ari-media-models) | 2 | owner action pending | Medium (torch.load) |
| [benro-polaris-firmware-patcher](https://github.com/blaineam/benro-polaris-firmware-patcher) | 3 | clean (2026-12-12) | Medium (CORS/CSRF on httpd; unverified build downloads) |

Skipped: forks, archived repos, two Advent of Code repos and this profile repo.

## Repository protections (2026-12-13)
Across all audited repos: the default branch cannot be deleted or force-pushed, release tags cannot be deleted or moved, and GitHub Actions must be pinned to commit SHAs. Rule definitions and the apply script are in the maintainer's private ledger.

## Re-running
Give AUDIT-PROMPT.md to a worker per repo (fill in OWNER/REPO). It reads the previous
`SECURITY-AUDIT.md`, audits again, fixes what it finds, loops until a clean pass, and appends a
history row with the new date.
