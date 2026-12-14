## Antigravity

Subagent for [Antigravity](https://antigravity.google/docs/subagents/).

| File          | Model tier | Description                                                       |
| ------------- | ---------- | ----------------------------------------------------------------- |
| `reviewer.md` | `inherit`  | Reviews work for issues, risks, gaps, and actionable improvements |

Antigravity custom subagent `.md` files only accept `inherit`, `flash_lite`, `flash`, or `pro` for `model` and do not support per-agent reasoning effort overrides, so `reviewer.md` uses `inherit` to run with the parent session's active model and thinking level.

## Prerequisites

- [Antigravity](https://antigravity.google/)

## Install

Run these commands from the repository root. If you already have a copy of this file in `~/.gemini/config/agents`, move it aside before creating the symlink.

```bash
# Mac / Linux
mkdir -p ~/.gemini/config/agents
ln -s "$PWD/ai/antigravity/reviewer.md" ~/.gemini/config/agents/reviewer.md
```

```powershell
# Windows - run as Administrator or enable Developer Mode
New-Item -ItemType Directory -Force -Path "$HOME/.gemini/config/agents"
New-Item -ItemType SymbolicLink -Path "$HOME/.gemini/config/agents/reviewer.md" -Target "$PWD/ai/antigravity/reviewer.md"
```
