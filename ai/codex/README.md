## Codex

Subagents for [Codex](https://developers.openai.com/codex/subagents/).

| File            | Description                                                                  |
| --------------- | ---------------------------------------------------------------------------- |
| `commiter.toml` | Suggests a Conventional Commit message for staged changes without committing |
| `reviewer.toml` | Reviews work for issues, risks, gaps, and actionable improvements             |

## Prerequisites

- [Codex](https://developers.openai.com/codex/)

## Install

Run these commands from the repository root. If you already have copies of these files in `~/.codex/agents`, move them aside before creating the symlinks.

```bash
# Mac
mkdir -p ~/.codex/agents
ln -s "$PWD/ai/codex/commiter.toml" ~/.codex/agents/commiter.toml
ln -s "$PWD/ai/codex/reviewer.toml" ~/.codex/agents/reviewer.toml
```

```powershell
# Windows - run as Administrator or enable Developer Mode
New-Item -ItemType Directory -Force -Path "$HOME/.codex/agents"
New-Item -ItemType SymbolicLink -Path "$HOME/.codex/agents/commiter.toml" -Target "$PWD/ai/codex/commiter.toml"
New-Item -ItemType SymbolicLink -Path "$HOME/.codex/agents/reviewer.toml" -Target "$PWD/ai/codex/reviewer.toml"
```
