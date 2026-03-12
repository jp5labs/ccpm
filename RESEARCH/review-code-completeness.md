# Code Completeness & Gap Analysis Report

**Date:** 2026-03-12
**Reviewer:** Claude Opus 4.6 (automated review)
**Scope:** Full CCPM repository — code, commands, scripts, infrastructure

---

## Executive Summary

CCPM is a **prompt-and-script framework** — there is no compiled application code. The "codebase" is the `.claude/` directory containing markdown skill definitions, bash scripts, Python services, and configuration files. The core PM workflow (PRD → Epic → Tasks → GitHub Issues → Parallel Agents) is **~85% complete**. The advanced discovery pipeline (Interrogate → Scope → Roadmap → Decompose) is **~60% complete** due to missing external dependencies. Infrastructure and deployment features are **~40% complete**.

---

## 1. Core PM Pipeline — 85% Complete

### What Works
- `pm/prd-new` — Full interactive PRD creation with frontmatter, quality checks
- `pm/prd-parse` — PRD to epic conversion
- `pm/epic-decompose` — Epic to numbered task files
- `pm/epic-sync` — Tasks to GitHub issues with sub-issue relationships
- `pm/epic-oneshot` — Combined decompose + sync
- `pm/issue-start` — Parallel agent launch with stream analysis
- `pm/issue-sync` — Progress updates posted as GitHub comments
- `pm/issue-close` — Complete with status update
- `pm/epic-start` — Full epic parallel execution
- Status commands (status, standup, blocked, in-progress, next)
- Init, validate, clean, help

### What's Incomplete

| Gap | Impact | Priority |
|-----|--------|----------|
| **`pm/epic-stop`** — Referenced in `epic-start` output but no command exists | Users have no way to gracefully stop parallel agents | **High** |
| **`pm/flow-diagram`** — Listed in README but no command file | README makes a promise the system can't deliver | **Medium** |
| **`pm/epic-merge`** — Exists but merge conflict handling is "defer to human" only | Users may expect automated resolution assistance | **Low** |
| **Shell script path confusion** — Commands reference both `ccpm/scripts/pm/` and `.claude/scripts/pm/` | Installation may route to wrong script location | **High** |
| **CLAUDE.md bootstrap** — README step 3 says `/init include rules from .claude/CLAUDE.md` but `.claude/CLAUDE.md` doesn't exist | First-run experience breaks at step 3 | **Critical** |

### Impact Assessment

The core pipeline is functional end-to-end for the happy path. The primary risk is the **script path confusion** — when CCPM is installed into a target project, commands like `pm/init`, `pm/validate`, `pm/help`, `pm/status`, `pm/standup` etc. route through `bash ccpm/scripts/pm/{name}.sh`. This `ccpm/` directory is the installed location created by the install script. But the repository also has `.claude/scripts/pm/` with the same scripts. If a user clones the repo directly (the alt install method), the `ccpm/` directory doesn't exist and these commands will fail.

---

## 2. Advanced Discovery Pipeline — 60% Complete

### What Exists
- `pm/interrogate` — Feature discovery through research + confirmation
- `pm/extract-findings` — Generate scope documents from database
- `pm/scope-discover` — Multi-section discovery
- `pm/scope-discover-section` — Single section discovery
- `pm/scope-research` — Fill discovery gaps
- `pm/scope-verify` — Gap analysis
- `pm/scope-generate` — Create a single PRD from scope
- `pm/scope-decompose` — Break discovery into PRDs
- `pm/scope-run` — Execute scope pipeline
- `pm/scope-status` — Show session state
- `pm/roadmap-generate` — Create MVP roadmap
- `pm/roadmap-verify` — Verify roadmap coverage
- `pm/roadmap-research` — Fill verification gaps
- `pm/decompose` — Break roadmap into PRDs

### Critical Missing Dependencies

| Dependency | Referenced By | What It Is | Impact |
|------------|-------------|------------|--------|
| **`/dr-refine`** | `interrogate`, `feature` | Deep research refinement command | **Pipeline-breaking** — interrogate can't refine scope |
| **`/dr-full`** | `interrogate`, `feature` | Full deep research execution | **Pipeline-breaking** — interrogate can't discover features |
| **`/dr`** | `feature`, `roadmap-research` | Basic deep research | **Pipeline-breaking** — feature orchestrator can't research |
| **PostgreSQL database** | `interrogate`, `extract-findings`, scope commands | Stores features, journeys, user types, integrations | **Pipeline-breaking** — all SQL operations fail |
| **`interview_schema.sql`** | `interrogate` pipeline | Database schema exists at `.claude/schemas/interview_schema.sql` but no auto-migration | Users must manually create tables |

### Impact Assessment

The discovery pipeline is the most sophisticated part of CCPM. It takes a vague idea through structured interrogation, deep research, scope generation, roadmap creation, and PRD decomposition. **However, without `/dr-refine`, `/dr-full`, and a PostgreSQL database, this entire pipeline is non-functional.** These appear to be external commands/tools that were part of the original development environment but are not bundled with CCPM.

The `/dr` commands may be from a separate "deep research" Claude Code extension. If so, this dependency should be documented in the README as a prerequisite, or the interrogate pipeline should gracefully degrade without it.

---

## 3. Autonomous Orchestrator (`pm/feature`) — 70% Complete

### What Exists
- Full 6-phase autonomous pipeline (Input → Discovery → PRD → Execution → Test → Output)
- Complexity classification (simple/medium/complex)
- Error handling with escalation at 7 repeated failures
- State management via `.claude/feature/{session}/` directory
- Resume capability via `--resume` flag

### What's Incomplete

| Gap | Impact | Priority |
|-----|--------|----------|
| **Missing `/dr-refine`, `/dr-full`, `/dr`** | Phase 0 (Requirements & Research) fails entirely | **Critical** |
| **No `--resume` parsing** | Command description mentions resume but no argument parsing logic | **Medium** |
| **`/pm:prd-complete` not documented** | Phase 4 calls this but its behavior is unclear | **Medium** |
| **Test loop auto-fix PRD creation** | Phase 5 creates "auto-fix PRDs" but no template or naming convention is established | **Low** |

### Impact Assessment

`pm/feature` is the crown jewel — a fully autonomous idea-to-code pipeline. But it chains together multiple skills that have their own dependencies. If the `/dr` commands and database are available, it could work end-to-end. Without them, it can only handle the "Simple" complexity path (direct PRD creation, skipping discovery).

---

## 4. Testing Infrastructure — 50% Complete

### What Exists
- E2E test harness (`testing/test-e2e.sh`) — well-engineered bash framework
- Assertion library (`testing/lib/assertions.sh`)
- Report generator (`testing/lib/report.sh`)
- Scenario loader (`testing/lib/scenario-loader.sh`)
- 4 test scenarios (example, inventory, saas-auth, simple-crud)
- Playwright test generation (`pm/generate-tests`)
- Journey testing (`pm/test-journey`)
- Persona generation (`pm/generate-personas`)
- Feedback generation and analysis (`pm/generate-feedback`, `pm/analyze-feedback`)

### What's Incomplete

| Gap | Impact | Priority |
|-----|--------|----------|
| **No unit tests for shell scripts** | 30+ scripts with no validation | **High** |
| **E2E tests require Claude API** | Can't run in CI without API key and budget | **Medium** |
| **No GitHub Actions workflow** | No automated testing on push/PR | **Medium** |
| **"Robert PM" naming** in test-e2e.sh | Branding inconsistency | **Low** |
| **No test for the core PM pipeline** | Only discovery pipeline is tested, not PRD→Epic→Task flow | **High** |
| **Playwright tests depend on running app** | Generate-tests creates tests but no app to run them against in isolation | **Medium** |

### Impact Assessment

The testing framework is architecturally sound but operationally incomplete. The E2E tests can validate the discovery pipeline but require Claude CLI access (API costs). No tests exist for the core PM workflow that most users will actually use. A contributor modifying a script has no automated way to validate their changes.

---

## 5. Deployment & Infrastructure — 40% Complete

### What Exists
- `pm/deploy` and `pm/deploy-skeleton` commands
- `pm/build-deployment` command
- K8s manifests for ccpm-infra service
- K8s manifests for supporting services (Ollama, MinIO, CloudBeaver)
- FastAPI webhook handler for merge-triggered doc regeneration
- Service setup scripts (`setup-service.sh`, `setup-base-services.sh`)
- Environment variable management (`env-to-k8s-secret.sh`, `sync-env-to-k8s.sh`)
- Finance-personal scaffold template with Dockerfiles and K8s manifests

### What's Incomplete

| Gap | Impact | Priority |
|-----|--------|----------|
| **No Kubernetes cluster setup guide** | Users need an existing cluster | **High** |
| **ccpm-infra service not documented** | Webhook handler exists but no setup instructions | **Medium** |
| **Only one scaffold template** (finance-personal) | Template system exists but limited selection | **Low** |
| **No Docker Compose alternative** | K8s-only deployment excludes simpler setups | **Medium** |
| **MinIO/CloudBeaver/Ollama not explained** | K8s manifests exist but purpose in CCPM workflow is unclear | **Medium** |
| **`deploy.sh` for ccpm-infra assumes specific registry** | Hardcoded or unconfigured container registry | **Medium** |

### Impact Assessment

The deployment infrastructure appears to be from the author's production environment and hasn't been generalized for community use. The K8s manifests, service scripts, and webhook handler work together but the relationship isn't documented. Most CCPM users won't need this infrastructure — it's for the multi-repo enterprise use case.

---

## 6. Cross-Cutting Concerns

### Broken References

| Source | References | Status |
|--------|-----------|--------|
| README.md | `/pm:flow-diagram` | **Command doesn't exist** |
| `pm/feature` | `/dr-refine`, `/dr-full`, `/dr` | **Commands don't exist in repo** |
| `pm/interrogate` | `/dr-refine`, `/dr-full` | **Commands don't exist in repo** |
| `pm/epic-start` | `/pm:epic-stop` | **Command doesn't exist** |
| `pm/init` | `.claude/CLAUDE.md` | **File doesn't exist** |
| `pm/init` | `scripts/pm/` (copy operation) | **Only works in CCPM repo itself, not target projects** |
| test-e2e.sh | `robert-e2e` temp dir naming | **Old project name** |
| `pm/validate` | `ccpm/scripts/pm/validate.sh` | **Requires `ccpm/` install directory** |

### Path Confusion

The repository has two overlapping script directories:
1. `.claude/scripts/pm/` — Scripts in the Claude Code convention location
2. `ccpm/scripts/pm/` — Scripts in an "installed" location

Commands that use `Bash(bash ccpm/scripts/pm/{name}.sh)` in their allowed-tools will fail when CCPM is cloned directly rather than installed via the install script. The install script creates the `ccpm/` directory by cloning the repo root.

### Dual Workflow: Worktree vs Branch

The system has rules and commands for both git worktrees and branches:
- `rules/worktree-operations.md` + `hooks/bash-worktree-fix.sh` + `pm/epic-start-worktree.md`
- `rules/branch-operations.md` + `pm/epic-start.md`

Both approaches are valid but the system should clearly document which is primary. Currently `epic-start` uses branches while `epic-start-worktree` uses worktrees, and the hooks are worktree-specific.

---

## 7. Priority Matrix

### Critical (Blocks core usage)
1. Fix `.claude/CLAUDE.md` reference or update README step 3
2. Document `/dr-refine`, `/dr-full`, `/dr` dependency (or make optional)
3. Resolve `ccpm/scripts/pm/` vs `.claude/scripts/pm/` path confusion

### High (Significantly impacts usefulness)
1. Add `pm/epic-stop` command
2. Document PostgreSQL requirement for discovery pipeline
3. Add unit tests for shell scripts
4. Add GitHub Actions CI workflow

### Medium (Quality of life)
1. Remove dead `docker-build-enforcement.sh` hook
2. Fix "Robert PM" naming in tests
3. Consolidate branch/worktree documentation
4. Auto-configure `settings.json` during init
5. Add Docker Compose as K8s alternative
6. Remove `/pm:flow-diagram` from README or implement it

### Low (Polish)
1. Add more scaffold templates
2. Document ccpm-infra webhook service
3. Add agent timeout/resource documentation
4. Add documentation generation agent
