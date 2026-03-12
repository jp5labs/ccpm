# Implementation Runbook — Getting CCPM Working End-to-End

**Date:** 2026-03-12
**Reviewer:** Claude Opus 4.6 (automated review)
**Purpose:** A comprehensive guide to go from zero to a fully functioning CCPM installation, covering everything the README assumes but doesn't state.

---

## Overview

The existing documentation (README.md, install/README.md) covers the happy path in about 4 steps. In practice, a full implementation requires understanding prerequisites, making configuration decisions, handling edge cases, and knowing which features require additional infrastructure. This runbook fills those gaps.

---

## Phase 1: Prerequisites

### 1.1 Required Tools

| Tool | Purpose | Install |
|------|---------|---------|
| **Claude Code CLI** | Runtime for all CCPM commands | `npm install -g @anthropic-ai/claude-code` |
| **GitHub CLI (`gh`)** | Issue management, labels, auth | `brew install gh` / `apt install gh` |
| **Git** (2.17+) | Version control, worktrees | Usually pre-installed |
| **Bash** (4.0+) | Script execution | Usually pre-installed |
| **Node.js** (18+) | Claude Code dependency | `nvm install 18` |

### 1.2 Optional Tools (Feature-Dependent)

| Tool | Required For | Install |
|------|-------------|---------|
| **PostgreSQL** (14+) | `pm/interrogate`, scope discovery, `pm/feature` (complex path) | `brew install postgresql` / `apt install postgresql` |
| **Docker** | `pm/deploy`, `pm/build-deployment`, scaffold templates | Docker Desktop or `apt install docker.io` |
| **kubectl** | K8s deployment commands | `brew install kubectl` |
| **ast-grep** | Code structure analysis (rule `use-ast-grep.md`) | `cargo install ast-grep` / `brew install ast-grep` |
| **Playwright** | `pm/generate-tests`, `pm/test-journey` | `npm install playwright` |
| **`/dr-refine`, `/dr-full`, `/dr`** | Discovery pipeline, `pm/interrogate`, `pm/feature` | **See Section 3.4 — Not bundled with CCPM** |

### 1.3 Accounts & Authentication

| Service | Purpose | Setup |
|---------|---------|-------|
| **GitHub account** | Issue tracking, code hosting | github.com |
| **Anthropic API key** | Claude Code operation | Set `ANTHROPIC_API_KEY` env var |
| **gh CLI auth** | GitHub operations | `gh auth login` |

---

## Phase 2: Installation

### 2.1 Method A: Install Script (Recommended for existing projects)

```bash
cd /path/to/your/project
curl -sSL https://automaze.io/ccpm/install | bash
```

**What this does:**
1. Clones the CCPM repo into your project directory
2. Removes the `.git` directory (detaches from CCPM repo)
3. Removes `.gitignore` and `install/` directory
4. Leaves you with the full CCPM file tree in your project root

**Result:** Your project now has:
- `.claude/` — All commands, rules, agents, hooks, scripts
- `ccpm/` — Symlinked/copied scripts for shell-backed commands
- `RESEARCH/` — Research documents (can be deleted)
- Various root files (README.md, LICENSE, screenshot.webp, etc.)

**Post-install cleanup:**
```bash
# Remove CCPM-specific files you don't need
rm -rf RESEARCH/ zh-docs/ screenshot.webp
# Keep: .claude/, ccpm/, README.md (or replace with your own)
```

### 2.2 Method B: Direct Clone (For CCPM development or evaluation)

```bash
git clone https://github.com/automazeio/ccpm.git
cd ccpm
```

**Important:** If using this method, commands that reference `ccpm/scripts/pm/` will work because the `ccpm/` directory is at the repo root. But you're working in the CCPM repo itself, so the GitHub origin protection rule will prevent creating issues.

**For evaluation, update the remote:**
```bash
# Fork the repo on GitHub first, then:
git remote set-url origin https://github.com/YOUR_USER/YOUR_FORK.git
```

### 2.3 Method C: Cherry-pick (For projects with existing `.claude/` directory)

```bash
# Clone CCPM to a temporary directory
git clone https://github.com/automazeio/ccpm.git /tmp/ccpm-source

# Copy only what you need
cp -r /tmp/ccpm-source/.claude/commands/pm/ .claude/commands/pm/
cp -r /tmp/ccpm-source/.claude/rules/ .claude/rules/
cp -r /tmp/ccpm-source/.claude/agents/ .claude/agents/
cp -r /tmp/ccpm-source/.claude/scripts/ .claude/scripts/
cp -r /tmp/ccpm-source/ccpm/ ccpm/

# Clean up
rm -rf /tmp/ccpm-source
```

---

## Phase 3: Configuration

### 3.1 Initialize CCPM

```bash
# In Claude Code:
/pm:init
```

**What init does:**
1. Checks for `gh` CLI (installs if missing via brew/apt)
2. Checks GitHub authentication (runs `gh auth login` if needed)
3. Installs `gh-sub-issue` extension for parent-child issue relationships
4. Creates `.claude/prds/`, `.claude/epics/`, `.claude/rules/`, `.claude/agents/`, `.claude/scripts/pm/` directories
5. Warns if remote origin points to `automazeio/ccpm` (template repo protection)
6. Creates GitHub labels (`epic`, `task`) if repo is accessible
7. Creates minimal `CLAUDE.md` if one doesn't exist

### 3.2 Create/Update CLAUDE.md

**The README says:** "Create CLAUDE.md with your repository information" and suggests `/init include rules from .claude/CLAUDE.md`.

**The reality:** `.claude/CLAUDE.md` doesn't exist in the repository. The init script creates a minimal root `CLAUDE.md` if none exists.

**What you should actually do:**

```bash
# If you don't have a CLAUDE.md yet, the init script creates one.
# Enhance it with project-specific instructions:
cat >> CLAUDE.md << 'EOF'

## Project Management

This project uses CCPM (Claude Code PM) for structured development.
- PRDs: `.claude/prds/`
- Epics: `.claude/epics/`
- Rules: `.claude/rules/`

Run `/pm:help` for available commands.
EOF
```

Or use the re-init command to enhance an existing CLAUDE.md:
```bash
/re-init
```

### 3.3 Configure Hooks (Optional but Recommended)

If you plan to use git worktrees for parallel development:

```bash
# Copy the example settings
cp .claude/settings.json.example .claude/settings.json
```

This enables the worktree bash fix hook. If you prefer branch-based workflow (no worktrees), skip this step.

### 3.4 Deep Research Commands (Required for Discovery Pipeline)

**The missing piece:** CCPM's discovery pipeline (`pm/interrogate`, `pm/feature` with complex path) requires three commands that are **not part of CCPM**:

- `/dr-refine` — Refines a research question through dialogue
- `/dr-full` — Executes comprehensive deep research
- `/dr` — Basic web research

**These appear to be from a separate tool or extension.** Options:

1. **Skip the discovery pipeline** — Use only the core PM workflow (prd-new → prd-parse → epic-decompose → epic-sync). This works perfectly without `/dr` commands.

2. **Create minimal stubs** — If you want the interrogation pipeline, create placeholder commands:
   ```bash
   # .claude/commands/dr-refine.md
   # .claude/commands/dr-full.md
   # .claude/commands/dr.md
   ```
   These would need to implement web research functionality (WebSearch tool + synthesis).

3. **Use the simple path in `pm/feature`** — The feature orchestrator classifies input complexity. Simple inputs (<500 words, single feature) skip discovery entirely and go directly to PRD creation.

### 3.5 Database Setup (Required for Discovery Pipeline)

If using `pm/interrogate`:

```bash
# Install PostgreSQL
brew install postgresql  # or apt install postgresql

# Create database
createdb ccpm

# Apply schema
psql ccpm < .claude/schemas/interview_schema.sql

# Set connection string
export DATABASE_URL="postgresql://localhost/ccpm"
```

**If not using the discovery pipeline, skip this entirely.**

### 3.6 Update .gitignore

Add CCPM working directories:

```bash
cat >> .gitignore << 'EOF'

# CCPM working files
.claude/epics/
.claude/feature/
.claude/interrogations/
.claude/scopes/
.claude/context/*.md
!.claude/context/README.md
EOF
```

---

## Phase 4: First Use — Core PM Workflow

### 4.1 Create Your First PRD

```bash
/pm:prd-new user-authentication
```

**What happens:**
1. Claude asks discovery questions about the feature
2. You discuss requirements, user stories, constraints
3. Claude writes a comprehensive PRD to `.claude/prds/user-authentication.md`
4. PRD includes frontmatter with status, timestamps

**Tips:**
- Be thorough in the brainstorming — this is your spec
- The PRD quality directly affects downstream task quality
- You can edit the PRD file manually after creation

### 4.2 Convert PRD to Epic

```bash
/pm:prd-parse user-authentication
```

**What happens:**
1. Reads the PRD from `.claude/prds/user-authentication.md`
2. Creates an epic with architectural decisions and technical approach
3. Writes to `.claude/epics/user-authentication/epic.md`

### 4.3 Break Epic into Tasks

```bash
/pm:epic-decompose user-authentication
# Or combine with sync:
/pm:epic-oneshot user-authentication
```

**What happens:**
1. Reads the epic
2. Creates numbered task files: `.claude/epics/user-authentication/001.md`, `002.md`, etc.
3. Each task has acceptance criteria, effort estimates, dependency info
4. If using `epic-oneshot`, also pushes to GitHub

### 4.4 Sync to GitHub

```bash
/pm:epic-sync user-authentication
```

**What happens:**
1. Creates an epic issue on GitHub with all task descriptions
2. Creates sub-issues for each task
3. Links sub-issues to epic using `gh-sub-issue` extension
4. Renames local files from `001.md` → `{issue-number}.md`
5. Applies labels (`epic:user-authentication`, `task:user-authentication`)

### 4.5 Start Development

**Option A: Single issue**
```bash
# First, analyze the issue for parallel work streams
/pm:issue-analyze 1235

# Then start work
/pm:issue-start 1235
```

**Option B: Full epic (parallel agents)**
```bash
/pm:epic-start user-authentication
```

**What happens with epic-start:**
1. Creates a branch: `epic/user-authentication`
2. Identifies ready issues (no unmet dependencies)
3. Analyzes each for parallel streams
4. Launches sub-agents for each stream
5. Agents work independently, commit to the branch
6. Progress tracked in `.claude/epics/user-authentication/updates/`

### 4.6 Monitor and Sync

```bash
# Check overall status
/pm:status

# Check specific epic
/pm:epic-show user-authentication

# Get next priority task
/pm:next

# Sync progress to GitHub
/pm:issue-sync 1235

# Daily standup
/pm:standup
```

### 4.7 Complete and Merge

```bash
# Close an issue
/pm:issue-close 1235

# When all issues done, merge the epic
/pm:epic-merge user-authentication

# Close the epic
/pm:epic-close user-authentication
```

---

## Phase 5: Advanced Usage

### 5.1 Context Management

```bash
# First time: create project context docs
/context:create

# Start of each session: load context
/context:prime

# End of session: update context
/context:update
```

Context files go to `.claude/context/` and include project brief, tech stack, patterns, progress, and style guide.

### 5.2 Autonomous Feature Development

If the `/dr` commands are available:

```bash
# Simple feature (auto-detects complexity)
/pm:feature "Add dark mode toggle to settings"

# From a requirements file
/pm:feature path/to/requirements.md

# Resume after failure
/pm:feature --resume session-name
```

### 5.3 Full Discovery Pipeline

With PostgreSQL and `/dr` commands configured:

```bash
# Interactive discovery
/pm:interrogate my-saas-app

# Extract findings to scope docs
/pm:extract-findings my-saas-app

# Generate roadmap
/pm:roadmap-generate my-saas-app

# Verify roadmap coverage
/pm:roadmap-verify my-saas-app

# Break into PRDs
/pm:decompose .claude/scopes/my-saas-app/07_roadmap.md

# Process all PRDs
/pm:batch-process
```

### 5.4 Import Existing Issues

```bash
/pm:import
```

Imports existing GitHub issues into the local CCPM file structure.

### 5.5 Bidirectional Sync

```bash
/pm:sync
# Or for specific epic:
/pm:sync user-authentication
```

Pulls changes from GitHub, pushes local changes, handles conflicts.

---

## Phase 6: Team Usage

### 6.1 Multiple Developers

- All developers run CCPM against the same GitHub repo
- GitHub issues are the source of truth
- Each developer can work on different epics simultaneously
- Use `/pm:sync` to stay current

### 6.2 Multiple Claude Instances

- Each Claude instance can work on different issues
- Use `pm/epic-start` to launch parallel agents on one machine
- Different machines can work on different epics
- Git branch isolation prevents conflicts

### 6.3 Human-AI Handoffs

- Claude starts work → human reviews PR
- Human creates issues → Claude picks them up with `/pm:import`
- Progress visible to everyone through GitHub issue comments

---

## Troubleshooting

### "Command not found" when running /pm:*

The commands are in `.claude/commands/pm/`. Ensure:
1. You're running inside Claude Code CLI
2. Your `.claude/` directory is in the project root
3. The `ccpm/` directory exists (for script-backed commands)

### GitHub authentication fails

```bash
gh auth login
gh auth status
```

### "Epic not found" errors

Check the file exists:
```bash
ls .claude/epics/{name}/epic.md
```

If not, you need to run `/pm:prd-parse {name}` first.

### Sub-issues not linking properly

Ensure the `gh-sub-issue` extension is installed:
```bash
gh extension list | grep sub-issue
# If missing:
gh extension install yahsan2/gh-sub-issue
```

### Shell scripts fail with permission denied

```bash
chmod +x .claude/scripts/pm/*.sh
chmod +x ccpm/scripts/pm/*.sh
chmod +x .claude/hooks/*.sh
```

### Commands reference `ccpm/scripts/pm/` but directory doesn't exist

This happens when CCPM was installed via direct clone instead of the install script:
```bash
# Create symlink
ln -s .claude ccpm
# Or copy scripts
mkdir -p ccpm/scripts/pm
cp .claude/scripts/pm/*.sh ccpm/scripts/pm/
```

### Worktree hook not working

1. Ensure `.claude/settings.json` exists (copy from `.claude/settings.json.example`)
2. Ensure hook script is executable: `chmod +x .claude/hooks/bash-worktree-fix.sh`
3. Enable debug mode: `export CLAUDE_HOOK_DEBUG=true`

### PostgreSQL connection fails (discovery pipeline)

```bash
# Check PostgreSQL is running
pg_isready

# Check database exists
psql -l | grep ccpm

# Apply schema if needed
psql ccpm < .claude/schemas/interview_schema.sql
```

---

## Decision Guide: What Do You Actually Need?

### Minimal Setup (Solo developer, small features)

**Install:** CCPM files only
**Configure:** `gh` CLI, GitHub auth
**Use:** `prd-new` → `prd-parse` → `epic-oneshot` → `issue-start`
**Skip:** Database, Docker, K8s, discovery pipeline, worktree hooks

### Standard Setup (Team, medium features)

**Install:** CCPM files + context system
**Configure:** `gh` CLI, GitHub auth, `.claude/settings.json`, CLAUDE.md
**Use:** Full core PM pipeline + context management + sync
**Skip:** Database, Docker, K8s, discovery pipeline

### Full Setup (Enterprise, large feature scopes)

**Install:** Everything
**Configure:** All of the above + PostgreSQL + `/dr` commands + Docker + K8s
**Use:** Everything including discovery pipeline, autonomous feature development, deployment
**Additional:** Set up ccpm-infra webhook service for multi-repo documentation

---

## Version Compatibility Notes

- CCPM is designed for Claude Code CLI — specific version requirements are not documented
- The hook system (`pre-tool-use`) requires Claude Code's hook API support
- The `gh-sub-issue` extension is a third-party tool that may have version constraints
- Shell scripts are designed for Bash 4.0+ (some use associative arrays)
- The worktree hook is POSIX-compliant (`#!/bin/sh`) for maximum compatibility

---

## What's NOT Documented Elsewhere

1. **The `ccpm/` vs `.claude/` script path issue** — This is the single most likely source of installation failures
2. **The `/dr` command dependency** — Critical for discovery pipeline, not mentioned in README
3. **PostgreSQL requirement** — Needed for interrogate pipeline, not mentioned in README
4. **The worktree vs branch choice** — Both are supported, neither is clearly marked as primary
5. **Hook auto-configuration** — Users must manually set up settings.json
6. **The `settings.local.json` purpose** — Exists but never explained
7. **The RESEARCH/ directory** — Contains valuable context about design decisions but isn't referenced from main docs
8. **The `ccpm.config` file** — Shell-sourced configuration that provides `gh_issue_create()` — not clear when/how it's sourced
9. **Template system limitations** — Only one template (finance-personal) exists; no mechanism to create custom templates
10. **The ccpm-infra webhook service** — Complete FastAPI app with K8s manifests but zero user-facing documentation
