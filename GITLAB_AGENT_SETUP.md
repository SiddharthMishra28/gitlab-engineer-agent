# GitLab Engineer — OpenCode Setup Guide

## Overview

This guide explains how to configure OpenCode with the GitLab MCP server and
the custom `gitlab-engineer` agent that accepts natural-language prompts,
implements changes on a feature branch, triggers CI/CD, and opens a Merge
Request when the build passes.

---

## 1. Prerequisites

| Requirement | Details |
|---|---|
| Node.js ≥ 18 | Required by `@zereight/gitlab-mcp` |
| OpenCode installed | `npm install -g opencode-ai` or follow the official docs |
| GitLab PAT | Token with `api` + `read_repository` scopes |

---

## 2. Environment Variables

Set these in your shell profile (`~/.bashrc`, `~/.zshrc`) **or** in a `.env`
file sourced before launching OpenCode.

```bash
# ── GitLab authentication ──────────────────────────────────
export GITLAB_PERSONAL_ACCESS_TOKEN="glpat-xxxxxxxxxxxxxxxxxxxx"

# For self-hosted GitLab (omit for gitlab.com):
export GITLAB_API_URL="https://gitlab.mycompany.com/api/v4"

# Default branch name in your repos:
export GITLAB_DEFAULT_BRANCH="main"

# ── Corporate HTTP proxy (if applicable) ───────────────────
export HTTPS_PROXY="http://username:password@proxy.mycompany.com:8080"
export HTTP_PROXY="http://username:password@proxy.mycompany.com:8080"
export NO_PROXY="localhost,127.0.0.1"

# If your proxy uses an internal CA certificate:
export NODE_EXTRA_CA_CERTS="/path/to/ca-cert.pem"
```

> **Security note:** Never hardcode credentials in `opencode.json`. Always
> use environment variables and the `{env:VAR}` interpolation syntax.

---

## 3. File Layout

Place the files as shown below (paths are relative to your project root):

```
your-project/
├── opencode.json                        ← main config (this repo)
└── .opencode/
    ├── prompts/
    │   └── gitlab-engineer.txt          ← agent system prompt
    └── agents/                          ← optional: override agents here
```

Copy the delivered files:

```bash
# From the outputs you received:
cp opencode.json           ./opencode.json
cp gitlab-engineer.txt     ./.opencode/prompts/gitlab-engineer.txt
```

---

## 4. Install the GitLab MCP Package

The `command` in `opencode.json` uses `npx -y` which installs on first run,
but for reproducibility (especially behind a proxy) install it globally first:

```bash
npm install -g @zereight/gitlab-mcp
```

Then change the command in `opencode.json` to avoid the npx download:

```json
"command": ["gitlab-mcp"]
```

---

## 5. Verify MCP Connectivity

```bash
# List registered MCP servers and their auth/connection status:
opencode mcp list

# Test the GitLab server specifically:
opencode mcp debug gitlab
```

A healthy output shows the server as `connected` and lists the available
GitLab tools (e.g. `gitlab_list_projects`, `gitlab_create_branch`, etc.).

---

## 6. Agent Architecture

```
User prompt
     │
     ▼
┌────────────────────┐   delegates planning   ┌──────────────────┐
│  gitlab-engineer   │ ──────────────────────►│  gitlab-planner  │
│  (primary agent)   │◄────────────────────── │  (subagent)      │
└────────────────────┘   returns plan         └──────────────────┘
     │
     │ delegates review
     ▼
┌──────────────────┐
│ gitlab-reviewer  │
│ (subagent)       │
└──────────────────┘
     │
     │ structured review report
     ▼
gitlab-engineer applies fixes → opens MR
```

### Agent summary

| Agent | Mode | Purpose | Can write files? |
|---|---|---|---|
| `gitlab-engineer` | primary | End-to-end orchestrator | ✅ Yes |
| `gitlab-planner` | subagent | Read-only analysis & planning | ❌ No |
| `gitlab-reviewer` | subagent | Diff review & feedback | ❌ No |

---

## 7. End-to-End Workflow (what happens when you send a prompt)

```
1. UNDERSTAND
   └─ gitlab-engineer reads your natural-language request.
      Asks for project path if not provided (e.g. mygroup/myrepo).

2. PLAN  [if change is large → spawns @gitlab-planner]
   └─ Reads repo tree, relevant source files, and .gitlab-ci.yml.
      Produces a step-by-step implementation plan.
      Confirms plan with you before proceeding.

3. CREATE BRANCH
   └─ gitlab MCP: create_branch
      Name format: feature/<slug>-<YYYYMMDD>

4. IMPLEMENT
   └─ Read each file → edit → commit (Conventional Commits style).
      [spawns @gitlab-reviewer for a pre-push review pass]

5. TRIGGER PIPELINE
   └─ gitlab MCP: create_pipeline on the feature branch.
      Reports pipeline URL to you.

6. MONITOR PIPELINE  (polls every 30 s, max 20 times)
   ├─ PASS → proceed to step 7.
   └─ FAIL → fetch job logs → analyse → fix → re-trigger (max 2 retries).
              If still failing → reports to you with log excerpts.

7. OPEN MERGE REQUEST
   └─ gitlab MCP: create_merge_request
      Source: feature branch  →  Target: default branch
      Returns MR URL to you.
```

---

## 8. Example Prompts

```
# Simple feature addition
"Add retry logic with exponential back-off to the HTTP client in
 src/http/client.py. Project: mygroup/backend-service"

# Bug fix
"The login endpoint in mygroup/auth-service is returning 500 when
 the email contains a plus sign. Please investigate and fix it."

# Refactor
"Refactor the database connection pool in mygroup/data-service to use
 the new async context manager pattern. Keep backward compatibility."
```

---

## 9. Proxy Troubleshooting

| Symptom | Fix |
|---|---|
| `ECONNREFUSED` on `opencode mcp debug gitlab` | Check `HTTPS_PROXY` is exported and correct |
| SSL certificate errors | Set `NODE_EXTRA_CA_CERTS` to your CA bundle path |
| MCP server hangs on startup | Increase `"timeout": 30000` in the `gitlab` MCP block |
| `npx` download fails behind proxy | Pre-install: `npm install -g @zereight/gitlab-mcp` |
| TUI can't connect to local server | Ensure `NO_PROXY=localhost,127.0.0.1` is set |

---

## 10. Security Hardening Checklist

- [ ] PAT scope limited to `api` + `read_repository` — do not use `sudo` scope
- [ ] PAT has an expiry date set (90 days recommended)
- [ ] `opencode.json` committed to git — ensure no literal secrets appear in it
- [ ] `.opencode/prompts/` added to `.gitignore` if prompts contain internal URLs
- [ ] Protected branches configured in GitLab to block direct pushes
- [ ] MR approval rules set so automated MRs still require human approval

---

## 11. Disabling / Enabling the Agent

To temporarily disable the GitLab MCP without removing config:

```json
"mcp": {
  "gitlab": {
    "enabled": false
  }
}
```

To disable only the `gitlab-engineer` agent:

```json
"agent": {
  "gitlab-engineer": {
    "disable": true
  }
}
```
