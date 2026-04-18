# Tasks: Personal Plugin Marketplace

**Input**: Design documents from `/specs/001-plugin-marketplace/`  
**Prerequisites**: plan.md ✓, spec.md ✓, research.md ✓, data-model.md ✓, quickstart.md ✓

**Organization**: Tasks are grouped by user story to enable independent implementation and testing.

## Format: `[ID] [P?] [Story] Description`

- **[P]**: Can run in parallel (different files, no dependencies)
- **[Story]**: Which user story this task belongs to (US1, US2, US3, US4)

---

## Phase 1: Setup (Plugin File Structure)

**Purpose**: Create all files required for the Claude Code plugin marketplace.

- [x] T001 Create `.claude-plugin/` directory at repo root
- [x] T002 Create `plugins/rabbit-r1-creation/.claude-plugin/` and `plugins/rabbit-r1-creation/agents/` directories
- [x] T003 [P] Create `.claude-plugin/marketplace.json` with `matt-plugins` catalog entry for `rabbit-r1-creation` (see data-model.md for exact schema)
- [x] T004 [P] Create `plugins/rabbit-r1-creation/.claude-plugin/plugin.json` with name `rabbit-r1-creation`, version `1.0.0`, and description (see data-model.md)
- [x] T005 Copy `~/.claude/agents/rabbit-r1-creation.md` → `plugins/rabbit-r1-creation/agents/rabbit-r1-creation.md`

**Checkpoint**: All 3 required files exist (`marketplace.json`, `plugin.json`, `rabbit-r1-creation.md` in `agents/`)

---

## Phase 2: Foundational (Validation)

**Purpose**: Confirm the plugin structure is schema-valid before any install or hosting step.

**⚠️ CRITICAL**: No install testing or GitHub push can happen until validation passes.

- [x] T006 Run `claude plugin validate .` from repo root and confirm zero errors
- [x] T007 Fix any validation errors reported (malformed JSON, missing required fields, invalid paths)

**Checkpoint**: `claude plugin validate .` exits with no errors — plugin structure is valid.

---

## Phase 3: User Story 1 — Install a Personal Skill in Any Project (Priority: P1) 🎯 MVP

**Goal**: Confirm the plugin is installable from a local path and the `rabbit-r1-creation` agent is immediately available in Claude Code after install.

**Independent Test**: Add marketplace from local path, install plugin, verify agent appears in Claude Code — all without pushing to GitHub.

- [x] T008 [US1] Add marketplace locally in Claude Code: `/plugin marketplace add ./` (run from repo root)
- [x] T009 [US1] Install plugin from local marketplace: `/plugin install rabbit-r1-creation@matt-plugins`
- [x] T010 [US1] Verify `rabbit-r1-creation` agent is available in Claude Code (check agents list or trigger a relevant prompt)
- [x] T011 [US1] Remove local marketplace test entry: `/plugin marketplace remove matt-plugins`

**Checkpoint**: User Story 1 complete — plugin installs from a local marketplace path and agent is immediately usable.

---

## Phase 4: User Story 2 — Add a New Skill to the Marketplace (Priority: P2)

**Goal**: Push the repo to GitHub as a public repository so the marketplace can be added via `owner/repo` shorthand — enabling cross-machine reuse and update propagation.

**Independent Test**: Add the marketplace using the GitHub shorthand and install the plugin on a fresh machine or project.

- [x] T012 [US2] Commit current state: `git add .claude-plugin/ plugins/ && git commit -m "feat: add rabbit-r1-creation plugin to personal marketplace"`
- [x] T013 [US2] Create public GitHub repo and push: `gh repo create mattfinlayson/curios-and-sundries --public --source=. --push`
- [x] T014 [US2] Add marketplace from GitHub: `/plugin marketplace add mattfinlayson/curios-and-sundries`
- [x] T015 [US2] Install plugin from GitHub-hosted marketplace: `/plugin install rabbit-r1-creation@matt-plugins`
- [x] T016 [US2] Verify agent is available; remove test marketplace entry: `/plugin marketplace remove matt-plugins`

**Checkpoint**: User Story 2 complete — marketplace is live on GitHub and installable via `owner/repo` shorthand.

---

## Phase 5: User Story 3 — Auto-Load Marketplace in Every Project (Priority: P3)

**Goal**: Configure user-level `~/.claude/settings.json` so the marketplace is auto-known and `rabbit-r1-creation` is auto-installed in every Claude Code project without any manual command.

**Independent Test**: Open a new project directory in Claude Code — `rabbit-r1-creation` agent is available without running `marketplace add` or `plugin install`.

- [x] T017 [US3] Edit `~/.claude/settings.json` to add `extraKnownMarketplaces` entry for `matt-plugins` pointing to `mattfinlayson/curios-and-subdries` (merge carefully with existing content — see data-model.md for exact JSON shape)
- [x] T018 [US3] Edit `~/.claude/settings.json` to add `enabledPlugins` entry `"rabbit-r1-creation@matt-plugins": true`
- [ ] T019 [US3] Open a brand-new project directory in Claude Code and confirm `rabbit-r1-creation` agent is listed without any manual install step

**Checkpoint**: User Story 3 complete — marketplace and plugin are globally configured; zero setup required in new projects.

---

## Phase 6: User Story 4 — Uninstall a Plugin (Priority: P4)

**Goal**: Confirm the standard Claude Code uninstall flow works correctly for this plugin and that edge cases (dependency warnings) behave as expected.

**Independent Test**: Uninstall `rabbit-r1-creation` and verify the agent is no longer listed; re-install to restore.

- [ ] T020 [US4] Temporarily set `"rabbit-r1-creation@matt-plugins": false` in `enabledPlugins` to disable auto-install
- [ ] T021 [US4] Run `claude plugin uninstall rabbit-r1-creation@matt-plugins` and confirm agent is no longer available in Claude Code
- [ ] T022 [US4] Restore `"rabbit-r1-creation@matt-plugins": true` in `enabledPlugins` and confirm agent reappears

**Checkpoint**: User Story 4 complete — install/uninstall lifecycle works correctly.

---

## Phase 7: Polish & Cross-Cutting Concerns

- [x] T023 [P] Add a `README.md` at `plugins/rabbit-r1-creation/README.md` describing what the agent does and when to use it
- [x] T024 [P] Add a top-level `README.md` at repo root documenting the marketplace structure and how to add new plugins in future
- [x] T025 Commit and push all remaining changes: `git add -A && git commit -m "docs: add README files for marketplace and plugin"`
- [x] T026 Run `claude plugin validate .` one final time to confirm everything is still valid after documentation additions

---

## Dependencies & Execution Order

### Phase Dependencies

- **Phase 1 (Setup)**: No dependencies — start immediately
- **Phase 2 (Validation)**: Depends on Phase 1 completion — BLOCKS all phases below
- **Phase 3 (US1)**: Depends on Phase 2 — local install test
- **Phase 4 (US2)**: Depends on Phase 3 passing — requires valid plugin before pushing to GitHub
- **Phase 5 (US3)**: Depends on Phase 4 — requires GitHub URL to configure `extraKnownMarketplaces`
- **Phase 6 (US4)**: Depends on Phase 5 — requires auto-install config in place to test disable/enable
- **Phase 7 (Polish)**: Depends on Phase 6 — final cleanup after all stories pass

### User Story Dependencies

- **US1**: Depends only on validation (Phase 2)
- **US2**: Depends on US1 passing (confirms plugin is valid before publishing)
- **US3**: Depends on US2 (requires live GitHub URL)
- **US4**: Depends on US3 (tests the full enable/disable lifecycle)

### Within Each Phase

- T003 and T004 can run in parallel (different files)
- T005 depends on T002 (directory must exist first)
- All other tasks within a phase are sequential

### Parallel Opportunities

```bash
# Phase 1 — run in parallel after T001 and T002:
Task T003: Create .claude-plugin/marketplace.json
Task T004: Create plugins/rabbit-r1-creation/.claude-plugin/plugin.json

# Phase 7 — run in parallel:
Task T023: Write plugins/rabbit-r1-creation/README.md
Task T024: Write repo-root README.md
```

---

## Implementation Strategy

### MVP First (User Story 1 Only)

1. Complete Phase 1: Setup (T001–T005)
2. Complete Phase 2: Validation (T006–T007)
3. Complete Phase 3: US1 local install test (T008–T011)
4. **STOP and VALIDATE**: Plugin installs and agent works from local path
5. Proceed to Phase 4 to publish on GitHub

### Full Delivery (All Stories)

1. Setup + Validation → plugin structure confirmed
2. US1 (local test) → confirms plugin is correct before publishing
3. US2 (GitHub push) → enables cross-machine reuse
4. US3 (global config) → removes all per-project setup friction
5. US4 (uninstall test) → confirms full lifecycle
6. Polish → docs and final validation

---

## Notes

- [P] tasks = different files, no dependencies within the phase
- [Story] label maps each task to its user story for traceability
- `claude plugin validate .` is the gate between setup and install testing
- The plugin file at `plugins/rabbit-r1-creation/agents/rabbit-r1-creation.md` is a copy of `~/.claude/agents/rabbit-r1-creation.md` — edits must be made in the repo copy going forward; the `~/.claude/agents/` version becomes the legacy copy
- Version bumps in `plugin.json` are required for `/plugin marketplace update` to propagate changes
