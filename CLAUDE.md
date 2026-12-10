# Instructions for Claude

## Security

This follows David's Security Standard (step 1: documentation only). **Project type: Data / ledger library (npm package, zero dependencies).**

The principle: layered security, stronger than most people think necessary, and invisible to users: no extra steps unless they truly protect someone. Integrity is the point: what people receive must be exactly what was sent (order a TV, get a TV, not an inflatable unicorn pool toy).

### Layer 1: every project

- **Accounts:** passkeys (phishing-resistant) on GitHub and Google; no SMS codes.
- **Repository:** `main` is protected from force-push and deletion (a ruleset); secret scanning and push protection are on; Dependabot is on; private vulnerability reporting is on. David changes these settings; Claude can't, so flag it if one looks off.
- **Process:** every change goes on a branch with a draft pull request. Nothing merges without David's clear yes. Tools and sessions get least-privilege access. Never commit secrets or personal data.
- **Integrity:** what people receive must be exactly what was sent. Pin dependencies with lockfiles, verify downloads against checksums, add no unreviewed third-party code, and keep automated checks so a protection can't silently disappear. No QR codes in printed material; use a short, readable address instead.
- **Privacy:** collect nothing that isn't needed. No tracking or analytics by default. Follow children's-data rules for anything students may use.
- **No sensitive information:** nothing exploitable goes into code, pages, comments, docs, commit messages or pull request text: no personal emails, phone numbers or home addresses; no account names beyond the public GitHub handle; no secrets, tokens or passwords; no internal hostnames, server paths, local file paths or environment details; no software or version banners, debug output or stack traces; no lists of connected services or accounts; no notes about where defences are weak; no `claude.ai/code/session` links. Error messages shown to users stay generic. Commits use the GitHub noreply address. Security notes describe what is protected, not how to get around it.
- **Before building:** list the security layers in the plan.

### Layer 2: APIs and data services

- Strong authentication (passkeys or OAuth), no shared passwords.
- Validate all input.
- Rate limiting.
- Least-privilege database access.
- Secrets live in a secrets manager, never in code.
- Logs carry no personal data.
- TLS everywhere, plus security headers.
- A dependency audit in CI on every pull request.

This is a library: it has no server, database or secrets of its own. The server-side rules apply to anything built on it (see `attestation-api`); for the library itself the live ones are: keep zero runtime dependencies, validate all input, keep the lockfile, and run a dependency audit in CI.

How to report a problem privately: see `SECURITY.md`.
