# Universal Refactoring Workflow (Claude)

Paste this entire file into your Claude **Project Instructions** (Claude.ai) or place it at your project root as `CLAUDE.md` (Claude Code).

Trigger: Say "execute refactor-plan", "execute refactor-exec", or "execute refactor-ver".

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
4. **Multi-client interfaces & contracts** (if targeting PC, H5, desktop, etc.): List shared API names, event names, route/interface paths, IPC or HTTP contracts; migration must preserve interface naming consistency.
5. **Risks & debt**: Known technical debt, deprecated APIs, security/compatibility constraints, test coverage gaps.

#### 1.2 Multi-Source Discovery (Fill In Easily-Missed Items)

After 1.1, **you must** cross-reference the following sources:

- **Git history** (strongly recommended): `git log --oneline -n 200`; `git tag -l`; `git branch -a` — identify historically implemented features and technical points.
- **Dependencies & scripts**: `package.json` scripts and dependencies — infer actual capabilities (e2e, i18n, theming, analytics, etc.).
- **Directory & naming**: Business semantics in directory tree and file names — fill gaps.
- **Tests & docs**: Existing test cases, README, design/requirements docs, CHANGELOG.

**Output**: Merge findings into `doc/refactor-old-project-analysis.md`; note "multi-source discovery completed (including Git history)" and main sources.

**Step 1 completion signal**: AI confirms "Step 1 complete, proceeding to Step 2 (New Project Standards)" before continuing; fill gaps first if any found.

---

### Step 2: New Project Standards (Socratic Multi-Round Confirmation)

**Goal**: Draft and confirm new standards with the requirements owner via **Socratic questioning** in **at least 3 rounds**; continue until the person says **"no additions, no questions"**.

#### 2.0 Initial Draft & Recommendations (Pre-Step)

- **Tech stack**: Target framework, language, state management, routing, UI, build — draft and recommendations.
- **Base standards**: Directory/module conventions, coding and collaboration standards.
- **Refactoring goals**: Architecture optimization, maintainability, performance improvement, standards unification — list candidates for human selection.
- **Interface & contract conventions** (required for multi-client projects): API/event/route naming consistency; must not break existing contracts.
- **Core requirements**: Compatibility, version, performance — may be "TBD" in draft.
- Write into `doc/refactor-new-project-standards.md`.

#### 2.1 Socratic Multi-Round Confirmation Workflow

**Principles**: Use "what / why / what if..." to drive specificity; **at least 3 rounds**; adapt topics flexibly; do not fill in answers on behalf of the person.

**Each round**:
1. Flexibly select the point to clarify based on current draft and conversation.
2. Generate clear Socratic questions for the requirements owner.
3. Wait for answers — **this is a natural pause point**.
4. Update `doc/refactor-new-project-standards.md`; record "final decision + reason" for disagreements.
5. Continue if fewer than 3 rounds or no confirmation; finalize and proceed to Step 3 when confirmed.

**End condition**: Requirements owner says **"no additions, no questions"** (or equivalent such as "confirmed", "all good").

**Output**: Confirmed `doc/refactor-new-project-standards.md`. **Migration plan must be based on this document.**

---

### Step 3: Migration Plan Based on New Project Standards

#### 3.0 Completeness Check (Required Before Drafting)

Use **Git history** and **dependencies/scripts** to cross-check the old project analysis doc; add missed items with note "added via completeness check". Plan must be based on the **updated** doc.

#### 3.1 Plan Drafting

Plan must include:
- **New project standards summary**: Tech stack, compatibility/version/performance in the plan's context.
- **Refactoring goals mapped to changes** (recommended): Tag each change with its primary goal.
- **Interface naming consistency assurance** (required for multi-client projects): "Before/after naming comparison" or "contracts that must not change".
- **Phase breakdown & change list**: Priorities, dependencies; acceptance criteria and self-test/manual boundary per step.
- **Risks & mitigations**: Technical risks, rollback and compatibility strategies.
- **Complete AI prompts**: Executable prompt for each change for direct use in Phase 2.

#### 3.2 Confirm with Requirements Owner

Use Socratic questioning to confirm scope, order, and acceptance criteria; update plan and note "confirmed with requirements owner" and date.

**End condition**: Requirements owner says **"no additions, no questions"** before wrap-up.

**Step 3 completion signal**: AI outputs "Step 3 complete — the entire Planning Phase (Phase 1) is fully complete". Update and re-confirm if plan needs adjustment — do not skip.

**After this phase**: "Phase 1 (Planning) is fully complete. To proceed to Phase 2 (Execution), say 'execute refactor-exec'."

---

## Phase 2: Execution (refactor-exec)

**Prerequisites**: Phase 1 complete; confirmed `doc/refactor-migration-plan.md` available.

**Phase goal**: Change-by-change implementation, self-testing, archiving, and key unit tests — ensuring **standardization and traceability**.

### Mode Selection: With or Without OpenSpec (opsx)?

| Situation | How to tell | Which path |
|-----------|-------------|------------|
| **Using opsx** | Project has opsx skill and commands (`/opsx-ff`, `/opsx-apply`, `/opsx-archive`) | → Path A: opsx workflow |
| **Not using opsx** | No opsx commands in project | → Path B: Pure AI + manual archiving |

> If the team hasn't adopted opsx, Path B achieves the same goals — "record what was done" and "traceability" — using manual Markdown documents.

### Path A: opsx Workflow

**A-1**: For each change, use `/opsx-ff` to generate spec documents. Batch processing allowed: `ff → apply → archive`.

**A-2**: Use `/opsx-apply` with the corresponding AI prompt; do not modify code directly. Self-test after each step or batch; produce self-test report (template in appendix).

**A-3 Archiving Rules**:
- **Auto-archive** (all conditions met): Self-test passes, internal changes only, no breaking changes, all regression covered → `/opsx-archive`, note "auto-archived".
- **Requires human confirmation** (any of the following): Submit to requirements owner; archive after confirmation.
  - Externally exposed API names, event names, routes, IPC channels changed
  - Breaking changes (data structure, storage key, incompatible dependency upgrade)
  - Incomplete regression coverage
  - Plan marks "requires human confirmation"

**A-4**: Repeat for all changes.

### Path B: Pure AI + Manual Archiving

**B-1**: Follow migration plan; update if situation not covered (confirm with person if necessary).

**B-2**: Self-test after each step or batch; produce report (template in appendix).

**B-3 Manual Archiving** (same criteria as A-3):
- Auto-archive: Write to `doc/refactor-archive/change-name.md`, note "auto-archived".
- Requires human confirmation: Write after confirmation, note confirmer and date.

**B-4**: Repeat for all changes.

### Step 3: Key Unit Tests & Test Report (Both Paths)

1. Identify key points: core components, state management, contracts, boundary logic.
2. Write or complete unit tests; ensure automated execution.
3. **Output**: Unit test report (template in appendix).

**After this phase**: "Phase 2 (Execution) is complete. To proceed to Phase 3 (Verification), say 'execute refactor-ver'."

---

## Phase 3: Verification (refactor-ver)

**Prerequisites**: Phase 2 complete; all changes implemented, self-tested/archived, unit-tested.

**Phase goal**: Final verification; **refactoring is complete** when all pass.

### Step 1: Output Manual Testing Procedure

Produce a **manual testing procedure doc** (template in appendix): environment setup, test scenarios, steps, expected results, pass/fail criteria, critical paths, regression items.

### Step 2: Manual Review

Requirements owner or designated reviewer executes the procedure; records results. Fix and re-review if anything fails.

### Step 3: Centralized Testing

Run in a **unified environment** (CI/CD or dedicated test machine). If no test lead: run acceptance cases for all changes + critical path regression; sign off. Prefer CI pipeline if available.

### Step 4: Completion Criteria

Both manual review and centralized tests pass → **Refactoring is complete**. Fix and re-test otherwise.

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
All scenarios "Pass" → procedure passes; any "Fail" requires recording and fixing before re-testing.

## IV. Sign-Off & Notes
- Executor sign-off: __________
```
