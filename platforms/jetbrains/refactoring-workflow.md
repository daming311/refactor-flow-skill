---
trigger: always
---

# Universal Refactoring Workflow (JetBrains AI Assistant)

Applicable to any project refactoring, executed in **three phases**. Trigger: In AI Assistant chat, say "execute refactor-plan", "execute refactor-exec", or "execute refactor-ver". Also supports `@rule:refactoring-workflow.en` for manual invocation.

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

**Output**: Merge findings into `doc/refactor-old-project-analysis.md`; note "multi-source discovery completed".

**Step 1 completion signal**: AI confirms "Step 1 complete, proceeding to Step 2" before continuing.

---

### Step 2: New Project Standards (Socratic Multi-Round Confirmation)

**Goal**: Draft and confirm new standards with the requirements owner via **Socratic questioning** in **at least 3 rounds**; continue until the person says **"no additions, no questions"**.

#### 2.0 Initial Draft & Recommendations (Pre-Step)

- **Tech stack**: Target framework, language, state management, routing, UI, build — draft and recommendations.
- **Base standards**: Directory/module conventions, coding and collaboration standards.
- **Refactoring goals**: Architecture optimization, maintainability, performance improvement, standards unification — list candidates.
- **Interface & contract conventions** (required for multi-client projects): API/event/route naming consistency; must not break existing contracts.
- **Core requirements**: Compatibility, version, performance — may be "TBD".
- Write into `doc/refactor-new-project-standards.md`.

#### 2.1 Socratic Multi-Round Confirmation Workflow

**Principles**: At least 3 rounds; adapt topics flexibly; do not fill in answers on behalf of the person.

**Each round**:
1. Flexibly select the point to clarify.
2. Generate clear Socratic questions for the requirements owner.
3. Wait for answers — **natural pause point**.
4. Update `doc/refactor-new-project-standards.md`.
5. Continue until person confirms "no additions, no questions"; then finalize and proceed to Step 3.

**End condition**: Requirements owner says **"no additions, no questions"** (or equivalent).

**Output**: Confirmed `doc/refactor-new-project-standards.md`. **Migration plan must be based on this document.**

---

### Step 3: Migration Plan Based on New Project Standards

#### 3.0 Completeness Check (Required Before Drafting)

Use **Git history** and **dependencies/scripts** to cross-check the old project analysis doc; add missed items with note "added via completeness check". Plan must be based on the **updated** doc.

#### 3.1 Plan Drafting

Plan must include:
- **New project standards summary**: Tech stack, compatibility/version/performance in the plan.
- **Refactoring goals mapped to changes** (recommended).
- **Interface naming consistency assurance** (required for multi-client projects).
- **Phase breakdown & change list**: Priorities, dependencies; acceptance criteria per step.
- **Risks & mitigations**: Technical risks, rollback strategy.
- **Complete AI prompts**: Executable prompt for each change.

#### 3.2 Confirm with Requirements Owner

Confirm scope, order, acceptance criteria; note "confirmed with requirements owner" and date.

**End condition**: Requirements owner says **"no additions, no questions"** before wrap-up.

**Step 3 completion signal**: AI outputs "Step 3 complete — Phase 1 (Planning) fully complete". Update and re-confirm if plan needs adjustment.

**After this phase**: "Phase 1 (Planning) is fully complete. To proceed to Phase 2 (Execution), say 'execute refactor-exec'."

---

## Phase 2: Execution (refactor-exec)

**Prerequisites**: Phase 1 complete; confirmed `doc/refactor-migration-plan.md` available.

### Mode Selection: With or Without OpenSpec (opsx)?

| Situation | How to tell | Which path |
|-----------|-------------|------------|
| **Using opsx** | opsx skill and commands installed | → Path A: opsx workflow |
| **Not using opsx** | No opsx commands | → Path B: Pure AI + manual archiving |

> If the team hasn't adopted opsx, Path B achieves the same goals using manual Markdown documents.

### Path A: opsx Workflow

**A-1**: Use `/opsx-ff` to generate spec documents per change. Batch processing allowed.

**A-2**: Use `/opsx-apply` with AI prompts; do not modify code directly. Self-test after each step; produce self-test report (template in appendix).

**A-3 Archiving Rules**:
- **Auto-archive**: All conditions met (internal changes only, no breaking changes, all regression items covered) → `/opsx-archive`.
- **Requires human confirmation**: Submit to owner; archive after confirmation.
  - Externally exposed contracts changed, breaking changes, incomplete regression coverage, or plan marks "requires human confirmation".

**A-4**: Repeat for all changes.

### Path B: Pure AI + Manual Archiving

**B-1**: Follow migration plan; update if situation not covered.

**B-2**: Self-test after each step; produce report (template in appendix).

**B-3**: Auto-archive to `doc/refactor-archive/change-name.md`, or require human confirmation per A-3 criteria.

**B-4**: Repeat for all changes.

### Step 3: Key Unit Tests & Test Report (Both Paths)

Identify key points, write/complete unit tests, produce unit test report (template in appendix).

**After this phase**: "Phase 2 complete. Say 'execute refactor-ver' to proceed to Phase 3."

---

## Phase 3: Verification (refactor-ver)

**Prerequisites**: Phase 2 complete.

### Step 1: Output Manual Testing Procedure

Produce manual testing procedure doc (template in appendix): environment setup, test scenarios, steps, expected results, pass/fail criteria.

### Step 2: Manual Review

Requirements owner executes procedure; records results. Fix and re-review if anything fails.

### Step 3: Centralized Testing

Run in unified environment (CI/CD or dedicated test machine). Minimum scope if no test lead: acceptance cases + critical path regression. Prefer CI pipeline.

### Step 4: Completion Criteria

Both manual review and centralized tests pass → **Refactoring is complete**.

---

## Appendix: Report Templates

### Self-Test Report Template

```markdown
# Self-Test Report — [Change Name]

- **Date**: YYYY-MM-DD
- **Change scope**: (brief)
- **Requires human confirmation before archiving**: Yes / No

## Test Environment
- OS / Runtime:
- Build/run command:

## Test Cases & Results

| # | Scenario | Expected | Actual | Pass/Fail |
|---|----------|----------|--------|-----------|
| 1 | …        | …        | …      | Pass/Fail |

## Conclusion & Archiving
- Result: All passed / Partial failures
- Plan: Auto-archived / Pending human confirmation
```

### Unit Test Report Template

```markdown
# Unit Test Report — [Project / Phase]

- **Date**: YYYY-MM-DD
- **Run command**:
- **Environment**:

## Results
- Total: &nbsp;&nbsp; Passed: &nbsp;&nbsp; Failed: &nbsp;&nbsp; Pass rate:

## Failed Cases

| Case | Failure Reason | Recommendation |
|------|----------------|----------------|

## Conclusion
- Met expectations: Yes / No
- Next steps:
```

### Manual Testing Procedure Template

```markdown
# Manual Testing Procedure — [Project]

- **Version / Build**:
- **Environment**:
- **Executor**: __________   **Date**: __________

## I. Environment Setup
- [ ] Build completed
- [ ] Required config/data ready

## II. Test Scenarios

### Scenario 1: [Name]
- **Steps**: 1. … 2. …
- **Expected**:
- **Actual**:
- **Pass / Fail**:

## III. Pass Criteria
All "Pass" → procedure passes; any "Fail" requires fix and re-test.

## IV. Sign-Off
- Executor: __________
```
