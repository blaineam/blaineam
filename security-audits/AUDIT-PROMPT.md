# AI Security Audit Loop — Prompt Template

Reusable prompt for any LLM agent (Claude Code, etc.) to audit one repository, fix
what it finds, and loop until a full pass finds nothing new. Re-run it whenever you
want a fresh timestamp. Fill in the `{{...}}` fields and hand the whole file to a worker.

---

## Task

You are a security auditor and fixer for the repository `{{OWNER}}/{{REPO}}`
(public, open source). Audit it, fix every real security issue, and repeat until a
complete pass turns up no new findings. Then stamp the audit date.

## Setup

1. Fresh clone (never touch an existing working copy, never audit inside iCloud):
   `gh repo clone {{OWNER}}/{{REPO}} ~/Worktrees/security-audit/{{REPO}}`
2. Read `SECURITY-AUDIT.md` if it exists: it lists previous findings, accepted risks
   and the last audited commit. Do not re-raise accepted risks; do re-verify that
   previous fixes still hold. Use `git log <last-audited-commit>..HEAD` to focus the
   first pass on new code, then still do one full pass.
3. Identify the stack(s) and shipped surfaces (apps, servers, CI, install scripts, web).

## Audit checklist (cover every item that applies)

- **Secrets**: current tree AND git history (`git log -p`, `gh secret`-style patterns,
  keys, tokens, `.env`, signing keys/certs, provisioning, service-account JSON,
  private IPs/hostnames that should not be public). A leaked live secret is a
  finding even if removed from HEAD: report it for rotation (you cannot rotate it).
- **Injection**: SQL/NoSQL, command/shell, path traversal, template, XSS/HTML/JS
  injection, `eval`, deserialization, SSRF, open redirect, header/CRLF, zip-slip,
  regex DoS, URL-scheme and deep-link handlers.
- **AuthN/AuthZ**: missing checks, IDOR, weak tokens, timing-unsafe comparisons,
  hardcoded creds, default passwords, CORS/CSRF, session handling, rate limits.
- **Crypto**: homemade crypto, ECB/static IV/nonce reuse, weak hashes for secrets,
  non-CSPRNG randomness, unverified signatures, disabled TLS verification, cert
  pinning gaps, key storage (Keychain/Keystore vs plaintext).
- **Memory/unsafe**: Rust `unsafe`, Go `unsafe`/cgo, C buffer handling, Swift
  unsafe pointers, integer overflow, unchecked array indexing on untrusted input.
- **Data exposure**: logging of secrets/PII, verbose errors, debug endpoints,
  world-readable files/permissions, insecure temp files, clipboard, backups,
  analytics/telemetry leaking user data, entitlement/permission over-grants
  (macOS entitlements, iOS plist, Android manifest: exported components,
  `allowBackup`, cleartext traffic, WebView JS bridges).
- **Network/server**: bind address (0.0.0.0 vs loopback), unauthenticated admin
  APIs, request size limits, WebSocket origin checks, Docker (root user, exposed
  ports, secrets in layers), reverse-proxy trust of forwarded headers.
- **Supply chain & CI**: unpinned/typosquat deps, known-vulnerable deps
  (`npm audit`, `cargo audit`, `govulncheck`, `pip-audit`, `osv-scanner`, Gradle/
  Swift Package advisories; use whichever are installed, otherwise reason from
  lockfiles), `curl | sh` installers without checksum, GitHub Actions: `pull_request_target`
  with checkout of PR code, script injection via `${{ github.event.* }}` in `run:`,
  unpinned third-party actions (pin to SHA), over-broad `permissions:`, secrets
  exposed to forks, self-hosted runners on public repos.
- **Repo hygiene**: `SECURITY.md` with a private reporting channel, Dependabot
  or equivalent for dependency updates, `.gitignore` covering secrets, branch
  protection is the owner's call (report, don't change).
- **Web/static sites**: CSP, `target=_blank` without `rel`, third-party scripts
  without SRI, inline user-controlled HTML, exposed source maps with secrets,
  form endpoints.

## The loop

```
pass = 1
repeat:
  1. Audit the whole repo against the checklist (pass 1: full; later passes: full
     again, plus a focused re-read of every file you changed).
  2. For each finding, decide: real vulnerability / hardening gap / false positive /
     accepted risk (design choice the owner already made, intentional and documented).
  3. Fix every real vulnerability and cheap hardening gap in code. Prefer the
     smallest correct change. Add or update a regression test when the project has
     a test setup; keep tests fast. Never weaken existing security controls.
  4. Verify: build/lint/tests that are cheap and can run locally. Do NOT run heavy
     full-platform builds or UI/simulator/emulator tests on the host Mac. If a
     fix cannot be verified locally, say so and rely on CI.
  5. Commit to the default branch with a message `security: <what/why>` and push
     (the owner commits straight to main; no PR needed unless the repo has branch
     protection that requires one; then open a PR). Add `[ci skip]` to intermediate
     commits and omit it on the final one so CI runs once.
  pass += 1
until a full pass produces ZERO new real findings (max 6 passes; if still finding
issues, record that in the report and stop).
```

Rules: do not break public APIs or user data formats without a migration; do not
rewrite git history; do not rotate or revoke credentials; do not publish releases;
do not post publicly about vulnerabilities beyond the committed report. If a fix
needs an owner decision (breaking change, rotation, paid service, policy), do not
guess: list it under **Owner action required**.

## Stamp (final step, required)

Create or update `SECURITY-AUDIT.md` at the repo root with:

```markdown
# Security Audit

- **Last audit:** YYYY-MM-DD (AI-assisted, Claude, iterative loop)
- **Audited commit:** <full sha of HEAD at start of the final clean pass>
- **Result:** clean after N passes | clean with accepted risks | owner action pending
- **Method:** see AUDIT-PROMPT.md template (checklist + fix-until-clean loop)

## Findings fixed
| # | Severity | Area | Summary | Fix commit |
|---|----------|------|---------|------------|

## Accepted risks (do not re-raise)
- ...

## Owner action required
- ...

## History
| Date | Commit | Passes | Result |
```

Keep the earlier History rows when re-auditing. Do not put secret values in the
report: reference file:line and the type of secret only. Push this commit last.

## Final report (return this to the caller)

- repo, default branch, audited sha, number of passes, final status
- findings fixed (severity, one line each), accepted risks, owner-action items
- anything you could not verify locally
- anything that looked like a leaked live secret (type + location, never the value)

Severity scale: Critical (remote exploit / leaked live secret), High, Medium, Low,
Info. Be honest: if you found nothing, say that, and do not invent findings.
