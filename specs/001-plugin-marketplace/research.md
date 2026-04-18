# Research: Personal Plugin Marketplace

**Branch**: `001-plugin-marketplace` | **Phase**: 0 | **Date**: 2026-04-18

## Decision Log

### 1. Plugin structure for subagent-only plugins

**Decision**: Use an `agents/` subdirectory inside the plugin directory. No `SKILL.md` or commands required.

**Rationale**: Claude Code auto-discovers agent files in `agents/` by convention — confirmed by inspecting installed plugins (`feature-dev`, `plugin-dev`, `hookify` all use this pattern). The `plugin.json` manifest does not need to explicitly list agent paths.

**Alternatives considered**: Explicit `agents` field in `plugin.json` — unnecessary; auto-discovery is the default and simpler.

**Concrete structure**:
```
plugins/rabbit-r1-creation/
├── .claude-plugin/
│   └── plugin.json
└── agents/
    └── rabbit-r1-creation.md
```

---

### 2. Marketplace catalog location

**Decision**: `.claude-plugin/marketplace.json` at the repository root.

**Rationale**: Required by the Claude Code plugin marketplace spec. The `.claude-plugin/` directory at the repo root is the expected location; Claude Code looks for `marketplace.json` there when the repo is added as a marketplace source.

**Alternatives considered**: None — this is a fixed convention.

---

### 3. Plugin source path in marketplace.json

**Decision**: Relative path `./plugins/rabbit-r1-creation`.

**Rationale**: Relative paths (starting with `./`) work for git-based marketplaces (GitHub). Since the repo will be hosted on GitHub and added via `owner/repo` shorthand, all relative paths resolve correctly relative to the marketplace root.

**Alternatives considered**: GitHub source object — unnecessary overhead when the plugin lives in the same repo.

---

### 4. Marketplace name

**Decision**: `matt-plugins`

**Rationale**: Short, personal, clearly not an Anthropic reserved name. Users (and the owner) will reference plugins as `rabbit-r1-creation@matt-plugins`. Kebab-case as required.

**Alternatives considered**: `curios-and-sundries` — too long and matches the repo name, which could cause confusion; `mattfinlayson-plugins` — verbose.

---

### 5. GitHub repository and cross-machine access

**Decision**: Push `curios-and-sundries` as a public GitHub repo under the owner's account (`mattfinlayson/curios-and-sundries`). Marketplace added via shorthand `mattfinlayson/curios-and-sundries`.

**Rationale**: Public repo requires no auth for installs or background auto-updates. The `gh` CLI can create the repo and push in one step.

**Alternatives considered**: Private repo — would require `GITHUB_TOKEN` for auto-updates; rejected per user preference.

---

### 6. Global auto-install configuration

**Decision**: Declare the marketplace in `extraKnownMarketplaces` and the plugin in `enabledPlugins` inside `~/.claude/settings.json`.

**Rationale**: This is the official mechanism for user-level auto-availability. With both set, the agent is present in every project without any per-project command.

**Configuration shape**:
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

---

### 7. Plugin version strategy

**Decision**: Start at `1.0.0`; increment manually in `plugin.json` whenever `rabbit-r1-creation.md` content changes.

**Rationale**: Claude Code uses version comparison to detect updates. Bumping on content change is the minimum required for `/plugin marketplace update` to propagate changes to installed instances.

**Alternatives considered**: Automated version bumping via git hooks — out of scope for v1.
