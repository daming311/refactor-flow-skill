---
applyTo: "**"
---

# Universal Refactoring Workflow (VS Code Copilot)

Applicable to any project refactoring, executed in **three phases**. Trigger: In Copilot Chat, say "execute refactor-plan", "execute refactor-exec", or "execute refactor-ver".

---

## Three-Phase Overview

| Phase | Trigger | Primary Output |
|-------|---------|----------------|
| **Phase 1: Planning** | `execute refactor-plan` | Old project analysis doc, new project standards doc, migration plan doc |
| **Phase 2: Execution** | `execute refactor-exec` | Change-by-change implementation, self-testing & archiving, unit test report |
| **Phase 3: Verification** | `execute refactor-ver` | Manual testing procedure, manual review record, centralized test results |

---

## Phase 1: Planning (refactor-plan)

**Output**: Human-confirmed new project standards doc + migration plan doc (with key points, risks, complete AI prompts).

### Phase Overview

```
Old project analysis → New project standards (confirmed with humans) → Migration plan based on standards (confirmed with humans)
```

### Step 1: Old Project Analysis

**Goal**: Build accurate understanding of the existing system; avoid missing features/technical points by relying solely on static code reading — use multi-source discovery.

#### 1.1 Basic Analysis (Static)

1. **Structure**: Entry points, build setup, main/sub-apps, configuration and deployment approach.
2. **Tech stack inventory**: Framework, language, state management, routing, UI library, build tools, runtime/compatibility constraints.
3. **Core capabilities & boundaries**: Core feature modules, external/internal APIs or contracts, data flow and persistence.
4. **Multi-client interfaces & contracts** (if targeting PC, H5, desktop, etc.): List shared API names, event names, route/interface paths, IPC or HTTP contracts across clients; migration must preserve interface naming consistency.
5. **Risks & debt**: Known technical debt, deprecated APIs, security/compatibility constraints, test coverage gaps.

#### 1.2 Multi-Source Discovery (Fill In Easily-Missed Items)

After 1.1, **you must** cross-reference the following sources:

- **Git history** (strongly recommended): `git log --oneline -n 200` — focus on feat/fix/refactor prefixes, identify historically implemented features; `git tag -l` for version milestones; `git branch -a` for branch-based features.
- **Dependencies & scripts**: `package.json` scripts and dependencies — infer actual capabilities used (e.g., e2e, i18n, theming, analytics).
- **Directory & naming**: Business semantics in directory tree and file names (e.g., `offline`, `payment`, `sync`) — fill gaps.
- **Tests & docs**: Existing test cases, README, design/requirements docs, CHANGELOG — extract feature lists and constraints.

**Output**: Merge 1.1 and 1.2 findings into `doc/refactor-old-project-analysis.md`; note "multi-source discovery completed (including Git history)" and main discovery sources.

**Step 1 completion signal**: Doc written. AI confirms "Step 1 complete, proceeding to Step 2 (New Project Standards)" before continuing; if obvious gaps found, fill them first.

---

### Step 2: New Project Standards (Socratic Multi-Round Confirmation)

**Goal**: Produce initial draft and recommendations, then use **Socratic questioning** to confirm with the requirements owner in **at least 3 rounds**; continue until the person explicitly says **"no additions, no questions"** before proceeding to Step 3.

#### 2.0 Initial Draft & Recommendations (Pre-Step)

- **Tech stack**: Target framework, language, state management, routing, UI, build, etc. — draft and recommendations.
- **Base standards**: Directory/module conventions, coding and collaboration standards — draft and recommendations.
- **Refactoring goals**: Goals for this refactoring (architecture optimization, maintainability, performance improvement, code standard unification, etc.) — list candidates in draft for human selection in round 2.1.
- **Interface & contract conventions** (required for multi-client projects): Specify API/event/route naming consistency; migration must not break existing contracts.
- **Core requirements**: Compatibility, version, performance — may be left as "TBD" in draft.
- Write the above into `doc/refactor-new-project-standards.md` for multi-round confirmation.

#### 2.1 Socratic Multi-Round Confirmation Workflow

**Principles**: Use "what / why / what if..." to drive specificity; **at least 3 rounds** of interaction; adapt topics flexibly based on conversation progress; continue until the person explicitly says **"no additions, no questions"**.

**Each round**:
1. Flexibly select the point to clarify based on current draft and existing answers.
2. Generate a set of clear Socratic questions for the requirements owner.
3. Wait for answers; **this is a natural pause point** — do not fill in answers on their behalf.
4. Update `doc/refactor-new-project-standards.md` based on answers; if disagreement, record "final decision + reason".
5. If fewer than 3 rounds or person hasn't confirmed, continue next round; if person explicitly confirms, finalize standards, end Step 2, proceed to Step 3.

**End condition**: Requirements owner explicitly says **"no additions, no questions"** (or equivalent) before proceeding to Step 3.

**Output**: `doc/refactor-new-project-standards.md` confirmed through Socratic multi-round interaction. **Migration plan must be based on this document.**

---

### Step 3: Migration Plan Based on New Project Standards

#### 3.0 Completeness Check (Required Before Drafting)

Before writing the migration plan, **you must** do a completeness check — use **Git history** (commits/tags/branches) and **dependencies/scripts** to cross-check the old project analysis doc; add any missed items to `doc/refactor-old-project-analysis.md` with note "added via completeness check". Plan must be based on the **updated** doc.

#### 3.1 Plan Drafting

Plan must include:
- **New project standards summary**: Tech stack, compatibility/version/performance/language/framework in the plan's context.
- **Refactoring goals mapped to changes** (recommended): Tag each change with its primary goal.
- **Interface naming consistency assurance** (required for multi-client projects): "Before/after naming comparison" or "contracts that must not change".
- **Phase breakdown & change list**: Priorities, dependencies; acceptance criteria and self-test/manual boundary per step.
- **Risks & mitigations**: Technical risks, collaboration risks, rollback and compatibility strategies.
- **Complete AI prompts**: Each change has an executable prompt for direct use in Phase 2.

#### 3.2 Confirm with Requirements Owner

Use Socratic questioning to confirm scope, order, and acceptance criteria block by block; update plan and note "confirmed with requirements owner" and date.

**End condition**: Requirements owner explicitly says **"no additions, no questions"** before proceeding to wrap-up.

**Step 3 completion signal**: Plan confirmed and annotated; AI outputs "Step 3 complete — the entire Planning Phase (Phase 1) is fully complete". If the plan needs adjustment during confirmation, update first then re-confirm — do not skip this step.

**Output**: Confirmed migration plan `doc/refactor-migration-plan.md` (with key points, risks, change list, complete AI prompts).

**After this phase**: Tell the user "Phase 1 (Planning) is fully complete. To proceed to Phase 2 (Execution), say 'execute refactor-exec'."

---

## Phase 2: Execution (refactor-exec)

**Prerequisites**: Phase 1 complete; confirmed `doc/refactor-migration-plan.md` available.

**Phase goal**: Strictly follow the migration plan for change-by-change implementation, self-testing, archiving, and key unit tests — ensuring **standardization and traceability**.

### Mode Selection: With or Without OpenSpec (opsx)?

| Situation | How to tell | Which path |
|-----------|-------------|------------|
| **Using opsx** | Project has opsx skill and commands (`/opsx-ff`, `/opsx-apply`, `/opsx-archive`) | → Path A: opsx workflow |
| **Not using opsx** | User hasn't mentioned opsx, explicitly said not to use it, or no opsx commands in project | → Path B: Pure AI + manual archiving |

> **Note on opsx**: If the team hasn't adopted opsx, Path B achieves the same goals — "record what was done" and "traceability" — using manual Markdown documents.

### Path A: opsx Workflow

**A-1**: For each change in the migration plan, use `/opsx-ff` to fast-generate spec documents. Batch processing allowed: `ff → apply → archive`, no need to generate all at once.

**A-2**: Follow the change list and dependency order; use `/opsx-apply` with the corresponding AI prompt from the plan as input; do not bypass `/opsx-apply` to modify code directly. Self-test after each step or batch (scope: current changes + regression items from plan); produce self-test report (template in appendix).

**A-3 Archiving Rules**:

- **Auto-archive** (all conditions met): Self-test fully passes → run `/opsx-archive`, note "auto-archived".
  - Change is internal only — no external interfaces/events/routes changed
  - No breaking changes (no data structure migration, storage format changes)
  - Self-test covered all regression items

- **Requires human confirmation before archiving** (any of the following): Produce self-test report and change summary, submit to requirements owner; archive only after confirmation.
  - Change involves externally exposed API names, event names, routes, IPC channels, or other contract items
  - Breaking changes (data structure adjustments, storage key changes, dependency upgrades introducing incompatibilities)
  - Self-test didn't cover all regression items; human supplemental verification needed
  - Plan explicitly marks "requires human confirmation"

**A-4**: Repeat A-1 through A-3 for the next batch of changes until all migration steps are complete.

### Path B: Pure AI + Manual Archiving

**B-1**: Use the migration plan as the sole reference; follow the change list and dependency order. If a situation is not covered, update the plan first (confirm with person if necessary) before continuing.

**B-2**: Self-test after each step or batch (scope: current changes + plan regression items); produce self-test report (template in appendix).

**B-3 Manual Archiving Rules** (same criteria as Path A-3):
- **Auto-archive**: Self-test passes and conditions met → write report and change description to `doc/refactor-archive/change-name.md`, note "auto-archived".
- **Requires human confirmation**: Submit to requirements owner; write record to `doc/refactor-archive/change-name.md` after confirmation, note "archived after human confirmation" with confirmer and date.

**B-4**: Repeat B-1 through B-3 for the next batch until all migration steps are complete.

### Step 3: Key Unit Tests & Test Report (Both Paths)

1. **Identify key points**: Core components, state management, cross-process/front-back-end contracts, error-prone boundary logic.
2. **Write or complete unit tests**: For the above key points; ensure automated execution.
3. **Output**: Unit test report (template in appendix).

**After this phase**: Tell the user "Phase 2 (Execution) is complete. To proceed to Phase 3 (Verification), say 'execute refactor-ver'."

---

## Phase 3: Verification (refactor-ver)

**Prerequisites**: Phase 2 complete; all migration changes implemented, self-tested/archived, and unit-tested.

**Phase goal**: Final verification through standardized manual testing and centralized testing; **refactoring is complete** when all pass.

### Phase Overview

```
Output manual testing procedure → Manual review → Centralized testing → All pass → Refactoring complete
```

### Step 1: Output Manual Testing Procedure

Based on the migration plan and product capabilities, produce a **manual testing procedure doc** (template in appendix), including:
- Environment setup, test scenarios, steps, expected results, pass/fail criteria.
- Critical paths, regression items, compatibility checks (if specified in the plan).

### Step 2: Manual Review

The requirements owner or designated reviewer executes the procedure and records results. Fix/optimize and re-review if anything fails.

### Step 3: Centralized Testing

**Definition**: Automated testing run in a **unified environment** (e.g., CI/CD pipeline or dedicated test machine) — distinct from individual developer local self-testing.

**If the team has no dedicated test lead**, the project lead executes the minimum scope: acceptance cases for all changes + full regression of critical business paths; record results and sign off; prefer reusing CI pipeline if available.

### Step 4: Completion Criteria

- **Both manual review and centralized tests pass** → **Refactoring is complete**.
- If anything fails, fix/optimize and re-review/re-test until everything passes.

---

## Appendix: Report Templates

### Self-Test Report Template

```markdown
# Self-Test Report — [Change Name]

- **Date**: YYYY-MM-DD
- **Change scope**: (brief description)
- **Requires human confirmation before archiving**: Yes / No

## Test Environment
- OS / Runtime:
- Build/run command:

## Test Cases & Results

| # | Scenario / Case | Expected Result | Actual Result | Pass/Fail |
|---|-----------------|-----------------|---------------|-----------|
| 1 | …               | …               | …             | Pass/Fail |

## Conclusion & Archiving
- Self-test conclusion: All passed / Partial failures (fix and re-test required)
- Archiving plan: Auto-archived / Pending human confirmation
```

### Unit Test Report Template

```markdown
# Unit Test Report — [Project / Phase Name]

- **Date**: YYYY-MM-DD
- **Run command**: (e.g., `npm run test`)
- **Environment**: Node version, test framework, etc.

## Test Results
- Total: &nbsp;&nbsp; Passed: &nbsp;&nbsp; Failed: &nbsp;&nbsp; Skipped: &nbsp;&nbsp; Pass rate:

## Failed Cases (if any)

| Case / Description | Failure Reason | Recommendation |
|--------------------|----------------|----------------|

## Conclusion
- Met expected coverage/pass rate: Yes / No
- Next steps:
```

### Manual Testing Procedure Template

```markdown
# Manual Testing Procedure — [Project / Refactoring Name]

- **Version / Build**:
- **Target Environment**:
- **Executor**: __________   **Execution Date**: __________

## I. Environment Setup
- [ ] Install/build steps completed
- [ ] Required accounts, data, and configuration prepared

## II. Test Scenarios & Steps

### Scenario 1: [Name]
- **Steps**: 1. … 2. …
- **Expected Result**:
- **Actual Result**:
- **Pass / Fail**:

## III. Pass Criteria
- All scenarios "Pass" → procedure passes; any "Fail" requires recording and fixing before re-testing.

## IV. Sign-Off & Notes
- Executor sign-off: __________
```
