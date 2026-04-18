# curios-and-sundries

Personal Claude Code plugin marketplace — a collection of reusable subagents and skills for use across projects.

## Marketplace name

`matt-plugins`

## Plugins

| Plugin | Type | Description |
|--------|------|-------------|
| [rabbit-r1-creation](plugins/rabbit-r1-creation/) | Subagent | Build and iterate on Rabbit R1 device creations |

## Install

Add this marketplace to Claude Code:

```bash
claude plugin marketplace add mattfinlayson/curios-and-sundries
claude plugin install rabbit-r1-creation@matt-plugins
```

Or to auto-install in every project, add to `~/.claude/settings.json`:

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

## Update

```bash
claude plugin marketplace update matt-plugins
```

## Adding a new plugin

1. Create `plugins/<name>/` with this structure:
   ```
   plugins/<name>/
   ├── .claude-plugin/
   │   └── plugin.json      # name, version, description
   └── agents/              # for subagents
       └── <name>.md
   ```
   Or `skills/<name>/SKILL.md` for slash-command skills.

2. Add an entry to `.claude-plugin/marketplace.json` under `plugins`.

3. Bump the `version` in `plugin.json` and in `marketplace.json`.

4. Commit and push. Run `claude plugin marketplace update` to propagate.
