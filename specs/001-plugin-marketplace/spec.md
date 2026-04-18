# Feature Specification: Personal Plugin Marketplace

**Feature Branch**: `001-plugin-marketplace`  
**Created**: 2026-04-18  
**Status**: Draft  
**Input**: User description: "I want to create my own plugin marketplace so I can reuse my skills and subagents. https://code.claude.com/docs/en/plugin-marketplaces"

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Install a Personal Skill in Any Project (Priority: P1)

The user opens a new Claude Code project on any machine, runs a single install command, and immediately has access to all their personal skills (slash commands) and subagents — without manually copying files.

**Why this priority**: This is the core job-to-be-done. Without this, the marketplace has no value.

**Independent Test**: Can be fully tested by adding the marketplace to a fresh Claude Code project and confirming personal slash commands are available.

**Acceptance Scenarios**:

1. **Given** the user is in a new project with no personal plugins installed, **When** they add the personal marketplace and install a plugin, **Then** the skill's slash command is available in Claude Code immediately.
2. **Given** the marketplace is already added, **When** the user runs the install command for a subagent plugin, **Then** the subagent is available for use without restarting.
3. **Given** the marketplace is configured in the project's `settings.json`, **When** a teammate (or the user on a second machine) opens the project, **Then** they are prompted to install the personal marketplace automatically.

---

### User Story 2 - Add a New Skill to the Marketplace (Priority: P2)

The user creates a new skill or subagent locally and adds it to the marketplace catalog so it becomes installable from any project.

**Why this priority**: The catalog must grow as the user creates new reusable components; adding new entries should be low-friction.

**Independent Test**: Can be fully tested by adding a new plugin directory and updating `marketplace.json`, then installing it in a separate project.

**Acceptance Scenarios**:

1. **Given** the user has a new `SKILL.md` file, **When** they add it as a plugin entry in `marketplace.json` with a `name`, `source`, and `description`, **Then** the skill is installable via `/plugin install`.
2. **Given** an updated `marketplace.json` pushed to the host repository, **When** the user runs `/plugin marketplace update`, **Then** the new plugin appears in the available catalog.
3. **Given** a malformed `SKILL.md` or `plugin.json`, **When** the user runs `claude plugin validate`, **Then** they get a specific error message identifying what to fix.

---

### User Story 3 - Auto-Load Marketplace in Every Project (Priority: P3)

The user configures their personal marketplace in user-level Claude Code settings so it is automatically known to every project they open, without having to run `marketplace add` each time.

**Why this priority**: Removes repetitive setup friction across projects.

**Independent Test**: Can be fully tested by opening a brand-new project directory and confirming the personal marketplace is already listed without any manual `add` step.

**Acceptance Scenarios**:

1. **Given** the marketplace is declared in the user-level `settings.json` under `extraKnownMarketplaces`, **When** the user opens any project, **Then** the marketplace is available for installing from without running `marketplace add`.
2. **Given** a plugin declared in `enabledPlugins` in user-level settings, **When** the user opens a new project, **Then** that plugin is already installed and its commands are available.

---

### Edge Cases

- What happens if the marketplace repository is private and the user opens Claude Code without git credentials configured?
- What if two plugins in the marketplace define the same slash command name — which one wins?
- What happens when the user edits a skill locally and forgets to push — the installed version and the local version diverge?

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: The marketplace MUST have a valid `marketplace.json` at `.claude-plugin/marketplace.json` in the repository root listing all personal plugins.
- **FR-002**: The `rabbit-r1-creation` subagent MUST be packaged as a plugin directory containing the agent definition file and a `plugin.json` manifest (name, description, version).
- **FR-004**: The marketplace repository MUST be pushed to GitHub so it can be added via `/plugin marketplace add owner/repo` for cross-machine use.
- **FR-005**: The marketplace MUST be addable to Claude Code via `/plugin marketplace add <source>` using either a local path or a git repository URL/shorthand.
- **FR-006**: Individual plugins MUST be installable via `/plugin install <plugin-name>@<marketplace-name>`.
- **FR-007**: The marketplace MUST be declarable in user-level `settings.json` under `extraKnownMarketplaces` so it is auto-known in every project.
- **FR-008**: The `rabbit-r1-creation` plugin MUST be declared in `enabledPlugins` in user-level `settings.json` so it is auto-installed in every project without any manual step.
- **FR-009**: The marketplace structure MUST pass `claude plugin validate` with no errors before being published.
- **FR-010**: Plugin versions in `plugin.json` MUST be bumped when skill or subagent content changes, so Claude Code can detect and apply updates.

### Key Entities

- **Marketplace Repository**: The git repository (or local directory) that contains `.claude-plugin/marketplace.json` and all plugin subdirectories. This is the single source of truth for personal plugins.
- **Plugin**: A directory containing a `plugin.json` manifest and one or more skill (`SKILL.md`) or agent definition files. Each plugin maps to one installable unit in Claude Code.
- **`marketplace.json`**: The catalog file listing every plugin by name, source path, and description. Claude Code reads this to know what is available.
- **`plugin.json`**: The per-plugin manifest declaring the plugin's name, version, and description.
- **`SKILL.md`**: The file that defines a slash command — its frontmatter describes the command, and its body is the prompt template.
- **User Settings (`settings.json`)**: The user-level Claude Code configuration where `extraKnownMarketplaces` and `enabledPlugins` are declared to make the marketplace and specific plugins globally available.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: Adding the marketplace and installing any plugin in a new project takes under 2 minutes.
- **SC-002**: After adding a new skill to the marketplace repository and pushing it, the skill is installable in another project in under 1 minute (after running `/plugin marketplace update`).
- **SC-003**: All plugins pass `claude plugin validate` with zero errors.
- **SC-004**: With `extraKnownMarketplaces` configured, the user never needs to run `marketplace add` again in any new project.

## Clarifications

### Session 2026-04-18

- Q: Where are the user's current skills and subagents? → A: In `~/.claude/` (global Claude Code config), but not everything there — user will specify which to include.
- Q: Which skills and subagents to include in the marketplace? → A: `rabbit-r1-creation` subagent only.
- Q: Where will the marketplace repo be hosted? → A: Needs to be pushed to GitHub as part of this work (not yet hosted).
- Q: Public or private GitHub repo? → A: Public — no authentication required for auto-updates.
- Q: Auto-install scope for rabbit-r1-creation? → A: Auto-install globally via `enabledPlugins` in user-level `settings.json`.

## Assumptions

- The initial marketplace contains exactly one plugin: the `rabbit-r1-creation` subagent, sourced from `~/.claude/agents/rabbit-r1-creation.md`.
- The `curios-and-sundries` repository needs to be pushed to GitHub as part of this work. Once hosted there, it will serve as the git-based marketplace source using relative-path plugin sources.
- The user's Claude Code version supports the plugin marketplace feature described in the referenced documentation.
- The GitHub repository will be public. No authentication is needed for marketplace updates or cross-machine installs.
- The marketplace name will not conflict with any reserved Anthropic marketplace names.
