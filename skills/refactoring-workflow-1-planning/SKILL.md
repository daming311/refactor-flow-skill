---
name: refactor-plan
description: Refactoring Workflow Phase 1 (Planning): old project analysis, new project standards (confirmed with humans), migration plan based on new standards. Produces new project standards doc and migration plan doc (with key points, risks, complete AI/OpenSpec prompts). Use when starting refactoring planning or drafting a migration plan. Trigger: Cursor command `/refactor-plan`, or say "refactor-plan" / "execute refactor-plan".
---

# Refactoring Workflow — Phase 1: Planning

> **Deployment dependency**: This Skill depends on `refactoring-workflow` (overview) and its `references/reference.md`. Deploy them together in sibling directories (e.g., `.cursor/skills/refactoring-workflow` and `.cursor/skills/refactoring-workflow-1-planning`).

**Output**: Human-confirmed **new project standards doc** + **migration plan doc** (with key points, risks, complete AI prompts or OpenSpec full-flow migration prompts). After completion, proceed to Phase 2 "Execution" and Phase 3 "Verification".

---

## Phase Overview

```
Old project analysis → New project standards (confirmed with humans) → Migration plan based on standards (confirmed with humans)
```

---

## Step 1: Old Project Analysis

**Goal**: Build accurate understanding of the existing system to support planning and decomposition; **avoid missing features/technical points by relying solely on static code reading** — use multi-source discovery in addition.

### 1.1 Basic Analysis (Static)

1. **Structure**: Entry points, build setup, main/sub-apps, configuration and deployment approach.
2. **Tech stack inventory**: Framework, language, state management, routing, UI library, build tools, runtime/compatibility constraints (use `package.json`, lockfile, config files).
3. **Core capabilities & boundaries**: Core feature modules, external/internal APIs or contracts, data flow and persistence.
4. **Multi-client interfaces & contracts** (if the project targets PC, H5, desktop, etc.): List **API names, event names, route/interface paths, IPC or HTTP contracts** shared across clients; migration **must preserve interface naming consistency** to prevent cross-client call failures. Compile an "API/event list" for reference during migration and execution. See reference: [Interface Naming Consistency & Multi-Client Contracts](../refactoring-workflow/references/reference.md#interface-naming-consistency--multi-client-contracts).
5. **Risks & debt**: Known technical debt, deprecated APIs, security/compatibility constraints, test coverage gaps.

### 1.2 Multi-Source Discovery (Fill In Easily-Missed Features & Technical Points)

After completing 1.1, **you must** cross-reference the following sources and merge findings into the analysis doc — this reduces omissions from "reading code/directories only" (see full guide: [references/reference.md — Multi-Source Feature & Technical Point Discovery](../refactoring-workflow/references/reference.md#multi-source-feature--technical-point-discovery), **actively read this file when you encounter this link**):

- **Git history** (strongly recommended): Commit messages, tags, branch names, merge/PR records — identify features and technical points implemented or iterated historically.
- **Dependencies & scripts**: `package.json` scripts and dependencies — infer actual capabilities used (e.g., e2e, i18n, theming, analytics).
- **Directory & naming**: Business semantics in directory tree and file names (e.g., `offline`, `payment`, `sync`) — fill gaps in the feature list.
- **Tests & docs**: Existing test cases, README, design/requirements docs, CHANGELOG — extract feature lists and constraints.

**Output**: Merge 1.1 and 1.2 findings into the old project analysis doc (e.g., `doc/refactor-old-project-analysis.md`), and note "multi-source discovery completed (including Git history)" along with the main discovery sources.

**Step 1 completion signal**: Old project analysis doc written. AI confirms "Step 1 complete, proceeding to Step 2 (New Project Standards)" before continuing; if obvious gaps are found, fill them first.

---

## Step 2: New Project Standards (Socratic Multi-Round Confirmation)

**Goal**: Produce an initial draft of new project standards and recommendations, then use **Socratic questioning** to confirm with the requirements owner in **at least 3 rounds** of interaction; each round flexibly selects points to clarify based on conversation progress, updating the standards doc based on responses — until the person explicitly says **"no additions, no questions"**. The confirmed standards become the basis for the migration plan.

### 2.0 Draft & Recommendations (Pre-Step)

- **Tech stack**: Initial draft and recommendations for target framework, language, state management, routing, UI, build/bundle, etc.
- **Base standards**: Directory/module conventions, coding and collaboration standards — draft and recommendations.
- **Refactoring goals**: Goals for this refactoring (e.g., **architecture optimization, maintainability, performance improvement, code standard unification**); list candidates in the draft for human selection or addition in round 2.1; each change in the migration plan can be tagged with its primary goal for acceptance tracking. See reference: [Refactoring Goals (Optimization, Maintainability, Performance)](../refactoring-workflow/references/reference.md#refactoring-goals-optimization-maintainability-performance).
- **Interface & contract conventions** (required for multi-client projects): For projects with shared APIs across PC, H5, desktop, etc., the standards must specify **API/event/route naming consistency** — migration must not break existing contracts to prevent multi-client call failures.
- **Core requirements**: Compatibility, version, performance, language/framework — may be left as "TBD" in the draft and confirmed via questioning in round 2.1.
- Write or update the above into `doc/refactor-new-project-standards.md` (or equivalent) for use in multi-round confirmation.

### 2.1 Socratic Multi-Round Confirmation Workflow (General)

**Principles**: Use "what / why / what if..." to drive specificity; briefly summarize each conclusion and ask the person to confirm before writing it into the doc. **At least 3 rounds of interaction with the requirements owner**; what to ask and which topic to focus on **adapts flexibly to conversation progress** — not fixed topics or sequence. Multiple rounds may address the same type of question; a round may not yet settle a standard and require further probing — until the person explicitly says **"no additions, no questions"** before proceeding to Step 3.

> **First-round starting point**: Prioritize "tech stack and scope boundaries" — this is the foundation for all subsequent decisions and typically where the most disagreement arises. E.g.: Is the framework/language already decided? What capabilities must be included vs. can be deferred? Are there externally committed APIs that must be preserved? Once these two areas are basically clear, deepen into other topics.

**Each round**:
1. **Flexibly select the point to clarify based on current draft and existing answers**: May cover tech stack, directory/standards, scope boundaries, compatibility/version/performance, additions or removals from draft, etc. — which topic to choose is determined at execution time (may reference example questions in `references/reference.md`, but do not copy round numbers or phrasing).
2. **Produce questions**: For the selected topic, generate **a set of clear questions** in Socratic style for the requirements owner.
3. **Wait for answers**: The requirements owner responds; **this is a natural pause point** — do not fill in answers on their behalf.
4. **Update standards based on answers**: Write confirmed results into the relevant section of `doc/refactor-new-project-standards.md`; if there is disagreement, record "final decision + reason".
5. **Continue or finish**: If fewer than 3 rounds have occurred, or if the person has not said "no additions, no questions", continue the next round (adapting topics and phrasing); if the person explicitly says **"no additions, no questions"** (or equivalent), **finalize the standards** (note "confirmed with [name]" and date), end Step 2, proceed to Step 3.

**End condition**: The requirements owner has no objections to the current standards and explicitly says **"no additions, no questions"** (or equivalent such as "confirmed", "all good") before proceeding to Step 3.

**Output**: New project standards doc (`doc/refactor-new-project-standards.md`) confirmed through Socratic multi-round interaction, containing draft, confirmation results per round, and final standards. **The migration plan must be based on this document.**

---

## Step 3: Migration Plan Based on New Project Standards

**Goal**: Produce an executable migration plan based on the confirmed new project standards; the plan becomes the sole reference for Phase 2 execution.

### 3.0 Feature & Technical Point Completeness Check (Required Before Drafting)

Before writing the migration plan, **you must** do a completeness check — use **Git history** (commits/tags/branches) and **dependencies/scripts** (`package.json` scripts, devDependencies) to cross-check the old project analysis doc, and add any missed features or technical points to `doc/refactor-old-project-analysis.md` with the note "added via completeness check". Subsequent plan content must be based on the **updated** analysis doc.

See guides: [references/reference.md — Multi-Source Feature & Technical Point Discovery](../refactoring-workflow/references/reference.md#multi-source-feature--technical-point-discovery) and [Completeness Check Timing](../refactoring-workflow/references/reference.md#completeness-check-timing) (**actively read this file when you encounter this link**).

**After completing 3.0**, proceed to 3.1–3.2 below to reduce omissions in the migration plan and re-scoping during execution.

### 3.1 Plan Drafting

1. **Inputs**: Step 1 old project analysis doc (including 3.0 updates) + **Step 2 human-confirmed new project standards doc**.
2. **Plan must include**:
   - **New project standards summary**: Tech stack, compatibility/version/performance/language/framework in the context of the plan.
   - **Refactoring goals mapped to changes** (recommended): List refactoring goals (optimization, maintainability, performance, etc.) and tag each change in the change list with its primary goal for acceptance and traceability.
   - **Interface naming consistency assurance** (required for multi-client projects): If PC, H5, desktop, etc. share interfaces, the plan must include a "before/after interface/event/route naming comparison" or a "contracts that must not change" list; each step's acceptance criteria must include multi-client call verification.
   - **Phase breakdown & change list**: Priorities, dependencies, parallel items; acceptance criteria and self-test/manual verification boundary per step.
   - **Risks & mitigations**: Technical risks, collaboration risks, rollback and compatibility strategies.
   - **Complete AI prompts or OpenSpec full-flow migration prompts**: Each change has an executable prompt or OpenSpec full-flow description for direct use in Phase 2. (**If not using opsx, only AI prompts are needed**; OpenSpec prompts are only for projects with opsx installed.)

### 3.2 Confirm with Requirements Owner

Use Socratic questioning (see [references/reference.md](../refactoring-workflow/references/reference.md#socratic-questioning--migration-plan-confirmation)) to confirm scope, order, and acceptance criteria block by block; update the plan and note "confirmed with requirements owner" and the date.

**End condition**: The requirements owner has no objections to the migration plan and explicitly says **"no additions, no questions"** (or equivalent such as "ok", "confirmed") before proceeding to wrap-up.

**Step 3 completion signal**: Migration plan confirmed with requirements owner and annotated; AI outputs "Step 3 complete — the entire Planning Phase (Phase 1) is fully complete". If the plan needs adjustment during confirmation, update first then re-confirm — do not skip this step.

**Output**: Confirmed migration plan doc (with new project standards summary, risks, change list and order, per-step acceptance criteria and self-test/manual boundary, **complete AI prompts or OpenSpec full-flow migration prompts**).

---

## After This Phase

- Deliverables: `doc/refactor-old-project-analysis.md`, `doc/refactor-new-project-standards.md`, migration plan doc (default: `doc/refactor-migration-plan.md`).
- **Closing output**: After completing all tasks in this phase, output the following (or equivalent):
  - "Phase 1 (Planning) is fully complete. Please review and confirm whether you have any additions. To proceed to Phase 2 (Execution), just say 'refactor-exec' — I will implement each change per `doc/refactor-migration-plan.md` (automatically selecting the OpenSpec workflow or manual archiving mode based on whether opsx is in use): execute changes, self-test, and archive."
