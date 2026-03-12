# CCPM Fork — Security Assessment

**Date:** 2026-03-12
**Scope:** Full repository audit of `ccpm` (Claude Code PM) for malicious code, security vulnerabilities, and fitness for use as a maintained fork.

---

## Overall Verdict

**Usable with caution — no evidence of malicious intent, but several real security issues exist.**

The codebase shows no signs of being intentionally malicious (no obfuscated code, backdoors, reverse shells, data exfiltration, or supply chain attacks). The security issues found are typical of a rapidly-developed internal tool that was open-sourced — credential leaks from dev environments, unsanitized inputs, and permissive shell scripts.

---

## CRITICAL — Credential Exposure in Tracked Files

| File | Exposed Data |
|------|-------------|
| `k8s/scheduler/secret.yaml` | Gmail address + App Password, PostgreSQL credentials (base64-encoded, not encrypted) |
| `scripts/inbox-monitor/.env` | Same credentials duplicated in plaintext |

These are **tracked in git** and persist in history even if deleted. The `.gitignore` does **not** exclude `.env` or `secret.yaml` files.

**Risk for this fork:** Low — these are the upstream maintainer's credentials, not yours.
**Risk going forward:** High — the same patterns will apply to any credentials you add without fixing `.gitignore`.

**Remediation:**
- Add `.env`, `.env.*`, and `**/secret.yaml` to `.gitignore`
- Remove tracked secrets from the index: `git rm --cached <file>`
- Consider sealed-secrets, SOPS, or external secret managers for Kubernetes

---

## CRITICAL — SQL Injection in Command Templates

Several commands (`extract-findings`, `generate-feedback`, `analyze-feedback`) embed `$ARGUMENTS` directly into SQL strings:

```bash
psql -t -c "SELECT ... WHERE session_name='$SESSION_NAME' ..."
```

User-supplied arguments flow unsanitized into queries. A crafted input like `'; DROP TABLE feature; --` would execute arbitrary SQL.

**Remediation:** Use parameterized queries or validate/sanitize inputs before interpolation.

---

## HIGH — Prompt Injection via Unvalidated Arguments

Commands like `issue-start` and `epic-decompose` interpolate `$ARGUMENTS` directly into agent prompts without escaping. A crafted argument could override agent instructions if untrusted users can invoke these commands.

**Remediation:** Implement input validation and escape special characters in prompt templates.

---

## HIGH — Unsafe File Operations in Shell Scripts

Multiple scripts perform recursive deletion without path validation:

| File | Operation |
|------|-----------|
| `.claude/scripts/pm/ccpm-pull.sh` | `rm -rf "$link"` |
| `.claude/scripts/planner-tui.sh` | `rm -rf ".claude/RESEARCH/$session"` |
| `.claude/scripts/test-pipeline-steps.sh` | `rm -rf "$test_dir"` |

If variables are empty or contain unexpected values, critical directories could be deleted.

**Remediation:** Add path validation before any `rm -rf` — confirm paths are within expected directories.

---

## HIGH — Unsafe Git Submodule Operations

`ccpm-pull.sh` accepts `$CCPM_REPO_URL` and `$CCPM_BRANCH` from environment variables without validation:

```bash
git submodule add -b "$CCPM_BRANCH" "$CCPM_REPO_URL" "$SUBMODULE_PATH"
```

An attacker controlling environment variables could clone arbitrary repositories.

**Remediation:** Validate URL format against an allowlist of expected hosts.

---

## HIGH — Webhook Handler Skips Signature Verification

`webhook_handler.py` skips signature verification if `WEBHOOK_SECRET` is empty — it logs a warning but proceeds to process the payload. If deployed without the secret set, any HTTP request would be accepted.

**Remediation:** Fail closed — reject requests when `WEBHOOK_SECRET` is not configured.

---

## MEDIUM — Hardcoded Insecure Registry

Build/deploy commands assume a local registry at `localhost:30500` over HTTP (no TLS). If used in a networked environment, image pulls/pushes are susceptible to MITM attacks.

**Remediation:** Use environment variables for registry configuration and warn on non-HTTPS registries.

---

## MEDIUM — No Audit Logging

Commands don't log who performed what actions, when, or from where. Security incident investigation would be difficult.

---

## MEDIUM — Unvalidated CLI Arguments Across All Commands

All command files use `$ARGUMENTS` without type checking or sanitization. Special characters, path traversal (`../../etc/passwd`), and unicode attacks are possible.

---

## LOW Risk / Non-Issues

- **No obfuscated or encoded payloads** — all code is readable
- **No outbound network calls** to suspicious endpoints — only `gh` CLI and configured services
- **No postinstall hooks** in `package.json` — dependencies are just Playwright and ws
- **No hidden executables** or files with misleading extensions
- **No credential harvesting** of local machine (no reads of `~/.ssh`, `~/.aws`, etc.)
- **Pre-tool-use hooks** (`bash-worktree-fix.sh`) just fix paths — benign

---

## Recommendations for Maintaining This Fork

1. **Fix `.gitignore` immediately** — add `.env`, `.env.*`, `**/secret.yaml`, `**/secrets/`
2. **Scrub upstream credentials** — `git rm --cached` the tracked secret files
3. **Review upstream diffs carefully before merging** — the `.claude/commands/pm/` directory (86 files, ~22K lines) is the primary attack surface since it defines what Claude Code will execute
4. **If using database features**, parameterize SQL queries
5. **If exposing commands to untrusted users**, add input validation to `$ARGUMENTS`
6. **Most sensitive areas to watch on upstream merges:**
   - `.claude/commands/` — agent behavior definitions
   - `.claude/agents/` — agent configurations
   - `.claude/hooks/` — pre/post execution hooks
   - `.claude/scripts/` — shell scripts executed by commands

---

## Summary Table

| Severity | Count | Primary Issues |
|----------|-------|----------------|
| CRITICAL | 2 | Credential exposure, SQL injection |
| HIGH | 4 | Prompt injection, unsafe file ops, submodule injection, webhook auth bypass |
| MEDIUM | 3 | Insecure registry, no audit logging, unvalidated arguments |
| LOW | 0 | No issues at this level warranting action |
