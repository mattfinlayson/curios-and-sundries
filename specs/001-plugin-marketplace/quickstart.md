# Quickstart: Personal Plugin Marketplace

**Branch**: `001-plugin-marketplace` | **Date**: 2026-04-18

End-to-end steps to go from zero to `rabbit-r1-creation` auto-available in every Claude Code project.

---

## Step 1 — Build the plugin structure

Create the directory layout in `curios-and-sundries/`:

```bash
mkdir -p .claude-plugin
mkdir -p plugins/rabbit-r1-creation/.claude-plugin
mkdir -p plugins/rabbit-r1-creation/agents
```

Create `.claude-plugin/marketplace.json`:
```json
{
  "name": "matt-plugins",
  "owner": {
    "name": "Matthew Finlayson",
    "email": "mattfinlayson@gmail.com"
  },
  "metadata": {
    "description": "Personal Claude Code plugins",
    "pluginRoot": "./plugins"
  },
  "plugins": [
    {
      "name": "rabbit-r1-creation",
      "source": "./plugins/rabbit-r1-creation",
      "description": "Build, scaffold, debug, and iterate on Rabbit R1 creations",
      "version": "1.0.0",
      "category": "development"
    }
  ]
}
```

Create `plugins/rabbit-r1-creation/.claude-plugin/plugin.json`:
```json
{
  "name": "rabbit-r1-creation",
  "version": "1.0.0",
  "description": "Build, scaffold, debug, and iterate on Rabbit R1 creations — static web apps for the Rabbit R1 device"
}
```

Copy the agent definition:
```bash
cp ~/.claude/agents/rabbit-r1-creation.md plugins/rabbit-r1-creation/agents/rabbit-r1-creation.md
```

---

## Step 2 — Validate

```bash
claude plugin validate .
```

Expected output: no errors. Fix any reported issues before continuing.

---

## Step 3 — Test locally

```bash
/plugin marketplace add ./
/plugin install rabbit-r1-creation@matt-plugins
```

Confirm the agent is available in Claude Code. Uninstall the local test marketplace after confirming:
```bash
/plugin marketplace remove matt-plugins
```

---

## Step 4 — Push to GitHub

Create the public repo and push:
```bash
gh repo create mattfinlayson/curios-and-sundries --public --source=. --push
```

---

## Step 5 — Configure global auto-install

Edit `~/.claude/settings.json` to add:
```json
{
  "extraKnownMarketplaces": {
    "matt-plugins": {
      "source": {
        "source": "github",
        "repo": "mattfinlayson/curios-and-sundries"
      }
    }
  },
  "enabledPlugins": {
    "rabbit-r1-creation@matt-plugins": true
  }
}
```

Merge carefully with any existing content in `settings.json`.

---

## Step 6 — Verify end-to-end

Open a new Claude Code project (or reload the current one). Confirm `rabbit-r1-creation` appears in the available agents list without running any install command.

---

## Updating the agent in future

1. Edit `plugins/rabbit-r1-creation/agents/rabbit-r1-creation.md`.
2. Bump `version` in both `plugin.json` and `marketplace.json`.
3. Commit and push.
4. Run `/plugin marketplace update` in any project to pull the latest.

## Adding a new plugin in future

1. Create `plugins/<new-name>/` with the same structure.
2. Add an entry to `.claude-plugin/marketplace.json`.
3. Bump marketplace version if desired.
4. Commit, push, and update.
