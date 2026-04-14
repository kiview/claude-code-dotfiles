# claude-code-dotfiles

My personal [Claude Code](https://claude.ai/code) configuration, synced across machines.

## What's tracked

| Path | Purpose |
|------|---------|
| `CLAUDE.md` | Global instructions loaded at every session start |
| `settings.json` | Model, plugins, permissions, environment |
| `skills/` | Custom skills (slash commands with logic) |

Everything else in `~/.claude/` (history, sessions, projects, memory, cache, telemetry) is machine-local and gitignored via a deny-by-default `.gitignore`.

## Setup on a new machine

**If `~/.claude/` doesn't exist yet:**

```bash
git clone https://github.com/kiview/claude-code-dotfiles.git ~/.claude
```

**If `~/.claude/` already exists** (Claude Code was already run):

```bash
cd ~/.claude
git init
git remote add origin https://github.com/kiview/claude-code-dotfiles.git
git fetch origin
git reset origin/main
git checkout -- .
```

This preserves existing machine-local state while pulling in the tracked config files.

## Marketplace plugins

Marketplace plugins are declared in `settings.json` under `enabledPlugins` and `extraKnownMarketplaces`. Claude Code installs these automatically on first run.
