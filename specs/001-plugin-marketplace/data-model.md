# Data Model: Personal Plugin Marketplace

**Branch**: `001-plugin-marketplace` | **Phase**: 1 | **Date**: 2026-04-18

## File System Entities

This feature is a configuration and file-structure project. "Data model" describes the required files, their schemas, and relationships.

---

### marketplace.json

**Location**: `<repo-root>/.claude-plugin/marketplace.json`  
**Purpose**: Catalog of all plugins available in this marketplace.

```json
{
  "name": "matt-plugins",
  "owner": {
    "name": "Matthew Finlayson",
    "email": "mattfinlayson@gmail.com"
  },
  "metadata": {
    "description": "Personal Claude Code plugins — subagents and skills for reuse across projects",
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

**Constraints**:
- `name` must be kebab-case, globally unique (not an Anthropic reserved name).
- Each plugin `name` must be unique within the catalog.
- `source` paths must start with `./` and must not contain `..`.

---

### plugin.json (per plugin)

**Location**: `<repo-root>/plugins/<plugin-name>/.claude-plugin/plugin.json`  
**Purpose**: Per-plugin manifest declaring identity and version.

```json
{
  "name": "rabbit-r1-creation",
  "version": "1.0.0",
  "description": "Build, scaffold, debug, and iterate on Rabbit R1 creations — static web apps for the Rabbit R1 device"
}
```

**Constraints**:
- `name` must match the entry in `marketplace.json`.
- `version` must be bumped (semver) whenever agent content changes, so Claude Code detects updates.

---

### rabbit-r1-creation.md (agent definition)

**Location**: `<repo-root>/plugins/rabbit-r1-creation/agents/rabbit-r1-creation.md`  
**Purpose**: Defines the subagent — its trigger description, allowed tools, and system prompt.

**Required frontmatter fields**:

| Field | Type | Description |
|-------|------|-------------|
| `name` | string | Agent identifier shown in Claude Code |
| `description` | string | Trigger description — Claude reads this to decide when to invoke the agent |
| `tools` | string (comma-separated) | Tools the agent is allowed to use |

**Source**: Copied verbatim from `~/.claude/agents/rabbit-r1-creation.md`.

---

### ~/.claude/settings.json (user-level config)

**Location**: `~/.claude/settings.json`  
**Purpose**: User-level Claude Code configuration; makes the marketplace and plugin globally available.

**Required additions**:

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

**Constraints**:
- `extraKnownMarketplaces` key must match the `name` in `marketplace.json`.
- `enabledPlugins` key format is `<plugin-name>@<marketplace-name>`.
- Settings are merged with any existing content — must not overwrite unrelated keys.

---

## Repository Layout (post-implementation)

```text
curios-and-sundries/
├── .claude-plugin/
│   └── marketplace.json          # Marketplace catalog (FR-001)
├── plugins/
│   └── rabbit-r1-creation/       # Plugin package (FR-002)
│       ├── .claude-plugin/
│       │   └── plugin.json       # Plugin manifest
│       └── agents/
│           └── rabbit-r1-creation.md  # Subagent definition
├── specs/
│   └── 001-plugin-marketplace/   # This feature's documentation
└── .specify/                     # Speckit tooling
```

---

## Lifecycle: Adding a New Plugin in Future

1. Create `plugins/<new-plugin>/` directory with required structure.
2. Add entry to `.claude-plugin/marketplace.json` under `plugins`.
3. Push to GitHub.
4. Run `/plugin marketplace update` in any Claude Code project.
5. Run `/plugin install <new-plugin>@matt-plugins` (or add to `enabledPlugins`).
