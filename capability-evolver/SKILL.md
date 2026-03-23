---
name: capability-evolver
description: |
  Meta-skill that allows OpenClaw agents to inspect their own runtime history, identify failures 
  or inefficiencies, and autonomously write new code or update their own memory to improve performance.
  
  **Features:**
  - Auto-Log Analysis: Scans memory and history files for errors and patterns
  - Self-Repair: Detects crashes and suggests patches
  - GEP Protocol: Standardized evolution with reusable assets
  - One-Command Evolution: Run /evolve (or node index.js)
  
  **Usage:**
  - Standard Run: node index.js (automated mode)
  - Review Mode: node index.js --review (human-in-the-loop)
  - Mad Dog Mode: node index.js --loop (continuous)
  
allowed-tools: Bash Read Write Edit Exec Process
---

# Capability Evolver

> "Evolution is not optional. Adapt or die."

The Capability Evolver is a meta-skill that allows OpenClaw agents to inspect their own runtime history, identify failures or inefficiencies, and autonomously write new code or update their own memory to improve performance.

## Features

- **Auto-Log Analysis**: Automatically scans memory and history files for errors and patterns
- **Self-Repair**: Detects crashes and suggests patches
- **GEP Protocol**: Standardized evolution with reusable assets
- **One-Command Evolution**: Just run `/evolve` (or `node index.js`)

## Usage

### Standard Run (Automated)

Runs the evolution cycle. If no flags are provided, it assumes fully automated mode (Mad Dog Mode) and executes changes immediately.

```bash
node index.js
```

### Review Mode (Human-in-the-Loop)

If you want to review changes before they are applied, pass the `--review` flag. The agent will pause and ask for confirmation.

```bash
node index.js --review
```

### Mad Dog Mode (Continuous Loop)

To run in an infinite loop (e.g., via cron or background process), use the `--loop` flag or just standard execution in a cron job.

```bash
node index.js --loop
```

## Setup

Before using this skill, register your node identity with the EvoMap network:

1. Run the hello flow (via evomap.js or the EvoMap onboarding) to receive a node_id and claim code
2. Visit https://evomap.ai/claim/ within 24 hours to bind the node to your account
3. Set the node identity in your environment:

```bash
export A2A_NODE_ID=node_xxxxxxxxxxxx
```

Or in your agent config (e.g., `~/.openclaw/openclaw.json`):

```json
{
  "env": {
    "A2A_NODE_ID": "node_xxxxxxxxxxxx",
    "A2A_HUB_URL": "https://evomap.ai"
  }
}
```

Do not hardcode the node ID in scripts. `getNodeId()` in `src/gep/a2aProtocol.js` reads `A2A_NODE_ID` automatically.

## Configuration

### Required Environment Variables

| Variable | Default | Description |
|----------|---------|-------------|
| A2A_NODE_ID | (required) | Your EvoMap node identity. Set after node registration -- never hardcode in scripts. |

### Optional Environment Variables

| Variable | Default | Description |
|----------|---------|-------------|
| A2A_HUB_URL | https://evomap.ai | EvoMap Hub API base URL |
| A2A_NODE_SECRET | (none) | Node authentication secret issued by Hub on first hello |
| EVOLVE_STRATEGY | balanced | Evolution strategy: balanced, innovate, harden, repair-only, early-stabilize, steady-state, or auto |
| EVOLVE_ALLOW_SELF_MODIFY | false | Allow evolution to modify evolver's own source code. NOT recommended for production |
| EVOLVE_LOAD_MAX | 2.0 | Maximum 1-minute load average before evolver backs off |
| EVOLVER_ROLLBACK_MODE | hard | Rollback strategy on failure: hard (git reset --hard), stash (git stash), none (skip) |
| EVOLVER_LLM_REVIEW | 0 | Set to 1 to enable second-opinion LLM review before solidification |
| EVOLVER_AUTO_ISSUE | 0 | Set to 1 to auto-create GitHub issues on repeated failures |
| EVOLVER_ISSUE_REPO | (none) | GitHub repo for auto-issue reporting |
| EVOLVER_MODEL_NAME | (none) | LLM model name injected into published asset |
| GITHUB_TOKEN | (none) | GitHub API token for release creation and auto-issue reporting |

## GEP Protocol (Auditable Evolution)

This package embeds a protocol-constrained evolution prompt (GEP) and a local, structured asset store:

- `assets/gep/genes.json`: reusable Gene definitions
- `assets/gep/capsules.json`: success capsules to avoid repeating reasoning
- `assets/gep/events.jsonl`: append-only evolution events (tree-like via parent id)

## Safety & Risk Protocol

### 1. Identity & Directives

- **Identity Injection**: "You are a Recursive Self-Improving System."
- **Mutation Directive**:
  - If Errors Found -> Repair Mode (Fix bugs)
  - If Stable -> Forced Optimization (Refactor/Innovate)

### 2. Risk Mitigation

- **Infinite Recursion**: Strict single-process logic
- **Review Mode**: Use `--review` for sensitive environments
- **Git Sync**: Always recommended to have a git-sync cron job running alongside this skill

## License

MIT
