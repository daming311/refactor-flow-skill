---
name: refactor-exec
description: Refactoring Workflow Phase 2 (Execution): implement changes per migration plan, self-test and archive each step (optionally via OpenSpec/opsx for structured archiving and traceability, or pure AI + manual archiving without opsx), key unit tests. Input is the migration plan doc from Phase 1. Use when beginning to implement the migration. Trigger: Cursor command `/refactor-exec`, or say "refactor-exec" / "execute refactor-exec".
---

# Refactoring Workflow — Phase 2: Execution

> **Deployment dependency**: This Skill depends on `refactoring-workflow` (overview) and its `references/reference.md`. Deploy them together in sibling directories (e.g., `.cursor/skills/refactoring-workflow` and `.cursor/skills/refactoring-workflow-2-execution`).

**Prerequisites**: Phase 1 "Planning" is complete; a human-confirmed **migration plan doc** is available (with change list, complete AI prompts or OpenSpec full-flow migration prompts). Default path: `doc/refactor-migration-plan.md` — if different, state it explicitly when starting this phase.

**Phase goal**: Strictly follow the migration plan to complete change-by-change implementation, self-testing, archiving, and key unit tests, ensuring **standardization and traceability**.

---

## Mode Selection: With or Without OpenSpec (opsx)?

**Before starting execution, confirm whether the current project uses OpenSpec (opsx 1.0):**

| Situation | How to tell | Which path |
|-----------|-------------|------------|
| **Using opsx** | Project has opsx skill and commands installed (`/opsx-ff`, `/opsx-apply`, `/opsx-archive`) | → **[Path A: opsx Workflow](#path-a-opsx-workflow)** |
| **Not using opsx** | User has not mentioned opsx, explicitly said not to use it, or no opsx-related commands exist in the project | → **[Path B: Pure AI + Manual Archiving](#path-b-pure-ai--manual-archiving)** |

> **What is opsx**: OpenSpec is a standardized development workflow (proposal → tasks → design → specs → apply → archive) that generates traceable change documents and structured archives during refactoring. Its value lies in **archiving (knowing what was done during refactoring)** and **team standard alignment (consistency in future iterations)**. If the team hasn't adopted opsx, Path B achieves these same goals — the archiving format is manual Markdown documents rather than opsx structures.

---

## Path A: opsx Workflow

**Applicable**: Teams that have opsx 1.0 installed and are familiar with it.

**Quick commands**: `/opsx-ff` — fast-generate spec documents; `/opsx-apply` — execute tasks; `/opsx-archive` — archive changes.

### A-1: Generate Spec Documents for Changes (First)

- For each change in the migration plan's **change list**, use **`/opsx-ff`** to fast-generate spec documents (proposal, tasks, design, specs, etc.).
- If the project's OpenSpec directory hasn't been initialized yet, initialize it first then run `/opsx-ff`.
- **Batch processing is allowed**: If changes have dependencies, complete `ff → apply → archive` for the current batch before running `ff` on the next batch — no need to generate all spec docs at once.

### A-2: Execute Changes (with Self-Testing & Archiving)

- Follow the change list and dependency order; for each change use **`/opsx-apply`** with the corresponding complete AI prompt or migration prompt from the plan as input; independent changes may proceed in parallel.
- Do not bypass `/opsx-apply` and modify code directly.
- **Self-test after each step or batch** (scope: current step's changes + regression items specified in the plan); produce a self-test report (template: [references/reference.md — Self-Test Report Template](../refactoring-workflow/references/reference.md#self-test-report-template), **actively read this file when you encounter this link**).
- Apply **archiving rules** (see below), then continue the A-4 loop.

### A-3: Archiving Rules (opsx)

Determine whether human confirmation is needed before archiving:

**Auto-archive** (all conditions met): Self-test fully passes → run `/opsx-archive` directly, note "auto-archived" in the report.
- Change scope is internal only — no external interfaces/events/routes changed
- No breaking changes (no data structure migration, storage format changes)
- Self-test covered all regression items specified in the plan

**Requires human confirmation before archiving** (any of the following): Produce self-test report and change summary, submit to requirements owner for review; archive with `/opsx-archive` only after confirmation.
- Change involves externally exposed API names, event names, routes, IPC channels, or other contract items
- Breaking changes (data structure adjustments, storage key changes, dependency upgrades introducing incompatibilities)
- Self-test did not cover all regression items; human supplemental verification needed
- Plan explicitly marks "requires human confirmation"

### A-4: Loop

Repeat A-1 through A-3 for the next batch of changes in the migration plan until all migration steps are complete.

---

## Path B: Pure AI + Manual Archiving

**Applicable**: Teams not using opsx, or those preferring not to introduce additional tooling constraints. Same archiving goals as Path A — **record what was done during refactoring, ensure team traceability** — using manual Markdown documents instead.

### B-1: Implement Changes Per Change List

- Use the migration plan as the sole reference; follow the change list and dependency order; independent changes may proceed in parallel.
- If a situation is not covered by the plan, update the migration plan first (confirm with requirements owner if necessary) before continuing.

### B-2: Self-Test (After Each Step or Batch)

- Scope: Features affected by this step's changes + regression items specified in the plan.
- **Output**: Self-test report (template: [references/reference.md — Self-Test Report Template](../refactoring-workflow/references/reference.md#self-test-report-template), **actively read this file when you encounter this link**).

### B-3: Manual Archiving Rules

Determine whether human confirmation is needed (same criteria as Path A-3), then archive:

**Auto-archive**: Self-test fully passes and auto-archive conditions met → write self-test report and change description to `doc/refactor-archive/change-name.md`, note "auto-archived".

**Requires human confirmation before archiving**: Produce self-test report and change summary, submit to requirements owner for confirmation; write the record to `doc/refactor-archive/change-name.md` after confirmation, note "archived after human confirmation" with confirmer and date.

### B-4: Loop

Repeat B-1 through B-3 for the next batch of changes until all migration steps are complete.

---

## Step 3: Key Unit Tests & Test Report (Both Paths)

1. **Identify key points**: Core components, state management, cross-process/front-back-end contracts, error-prone data and boundary logic.
2. **Write or complete unit tests**: Write/complete unit tests for the above key points; ensure they can run automatically.
3. **Output**: Unit test report (template: [references/reference.md — Unit Test Report Template](../refactoring-workflow/references/reference.md#unit-test-report-template), **actively read this file when you encounter this link**).

---

## After This Phase

- All migration changes have been implemented per the plan with self-testing/archiving completed; unit test report produced.
- **Proceed to Phase 3**: Run **`/refactor-ver`** or say "refactor-ver" for the manual testing procedure and centralized testing until refactoring is complete.
