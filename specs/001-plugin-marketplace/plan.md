# Implementation Plan: Personal Plugin Marketplace

**Branch**: `001-plugin-marketplace` | **Date**: 2026-04-18 | **Spec**: [spec.md](spec.md)  
**Input**: Feature specification from `/specs/001-plugin-marketplace/spec.md`

## Summary

Package the `rabbit-r1-creation` subagent into a Claude Code plugin, create a personal `marketplace.json` catalog in this repository, push it to GitHub as a public repo, and configure user-level `settings.json` so the agent auto-installs in every project.

## Technical Context

**Language/Version**: N/A — configuration and file-structure task only  
**Primary Dependencies**: Claude Code CLI (already installed), `gh` CLI (for GitHub repo creation)  
**Storage**: Git repository files + `~/.claude/settings.json`  
**Testing**: `claude plugin validate .` + manual install test  
**Target Platform**: Local Linux machine + GitHub (public)  
**Project Type**: Configuration / infrastructure setup  
**Performance Goals**: Install in <2 min (SC-001); publish new plugin in <1 min (SC-002)  
**Constraints**: Must comply with Claude Code plugin marketplace schema; marketplace name must not be Anthropic-reserved  
**Scale/Scope**: Single user, 1 plugin (rabbit-r1-creation) at launch

## Constitution Check

The project constitution is unpopulated (template only). No gates apply. This plan proceeds without constitutional constraints.

*Re-check after Phase 1*: No violations introduced — this is a pure file-structure and configuration task with no code, no dependencies, and no architectural patterns that would conflict with any standard constitution principle.

## Project Structure

### Documentation (this feature)

```text
specs/001-plugin-marketplace/
├── plan.md          ✓ this file
├── research.md      ✓ Phase 0 output
├── data-model.md    ✓ Phase 1 output
├── quickstart.md    ✓ Phase 1 output
└── tasks.md           Phase 2 output (/speckit.tasks — not yet created)
```

### Source Code (repository root)

```text
curios-and-sundries/
├── .claude-plugin/
│   └── marketplace.json          # Marketplace catalog
├── plugins/
│   └── rabbit-r1-creation/       # Plugin package
│       ├── .claude-plugin/
│       │   └── plugin.json       # Plugin manifest
│       └── agents/
│           └── rabbit-r1-creation.md  # Subagent definition (copied from ~/.claude/agents/)
├── specs/                        # Speckit documentation (already exists)
└── .specify/                     # Speckit tooling (already exists)
```

**Structure Decision**: Flat single-level plugins directory. Each plugin gets its own subdirectory with `.claude-plugin/` manifest and `agents/` content. This mirrors the convention used by `claude-code-plugins` and `claude-plugins-official`.

## Implementation Phases

### Phase 1: File structure and plugin packaging

1. Create `.claude-plugin/marketplace.json` — marketplace catalog with `matt-plugins` name
2. Create `plugins/rabbit-r1-creation/.claude-plugin/plugin.json` — plugin manifest v1.0.0
3. Copy `~/.claude/agents/rabbit-r1-creation.md` → `plugins/rabbit-r1-creation/agents/rabbit-r1-creation.md`
4. Run `claude plugin validate .` — must pass with zero errors

### Phase 2: Local testing

5. Add marketplace locally: `/plugin marketplace add ./`
6. Install plugin: `/plugin install rabbit-r1-creation@matt-plugins`
7. Confirm agent is available; remove local marketplace test entry

### Phase 3: GitHub hosting

8. Create public GitHub repo: `gh repo create mattfinlayson/curios-and-sundries --public --source=. --push`
9. Verify marketplace is reachable: `/plugin marketplace add mattfinlayson/curios-and-sundries`

### Phase 4: Global auto-install configuration

10. Update `~/.claude/settings.json` with `extraKnownMarketplaces` and `enabledPlugins`
11. Open a new project and confirm `rabbit-r1-creation` is auto-available

## Complexity Tracking

No constitution violations. Table not applicable.
