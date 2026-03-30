---
name: refactor-ver
description: Refactoring Workflow Phase 3 (Verification): manual testing procedure, manual review, centralized testing — refactoring is complete when all pass. Use after migration execution is complete. Trigger: Cursor command `/refactor-ver`, or say "refactor-ver" / "execute refactor-ver".
---

# Refactoring Workflow — Phase 3: Verification

> **Deployment dependency**: This Skill depends on `refactoring-workflow` (overview) and its `references/reference.md`. Deploy them together in sibling directories (e.g., `.cursor/skills/refactoring-workflow` and `.cursor/skills/refactoring-workflow-3-verification`).

**Prerequisites**: Phase 2 "Execution" is complete; all migration changes have been implemented per the plan with self-testing/archiving and unit tests completed.

**Phase goal**: Final verification through a standardized manual testing procedure and centralized testing; **refactoring is complete** when all pass.

---

## Phase Overview

```
Output manual testing procedure → Manual review → Centralized testing → All pass → Refactoring complete
```

---

## Step 1: Output Manual Testing Procedure

Based on the migration plan and product capabilities, produce a **manual testing procedure doc** (template: see [references/reference.md](../refactoring-workflow/references/reference.md#manual-testing-procedure-template) in the refactoring-workflow directory, **actively read this file when you encounter this link**), including:

- Environment setup, test scenarios, steps, expected results, pass/fail criteria.
- Critical paths, regression items, compatibility checks (if specified in the plan).

---

## Step 2: Manual Review

The requirements owner or designated reviewer executes the procedure and records results (pass/fail, issue descriptions with screenshots or logs). If anything fails, fix/optimize and re-review.

---

## Step 3: Centralized Testing

**Definition**: Centralized testing refers to automated testing run in a **unified environment** (e.g., CI/CD pipeline or dedicated test machine), distinct from individual developer local self-testing. Scope may include: full regression suite, E2E/integration tests (if any), critical path tests specified in the migration plan, and compatibility tests (if specified).

The specific scope is confirmed by the requirements owner or test lead in the plan or verification phase. **If the team has no dedicated test lead**, default to the project lead (or main developer) executing the minimum scope: acceptance cases for all changes in the migration plan + full regression of critical business paths; record results and sign off; if the project has CI, prefer reusing the CI pipeline.

After manual review passes (or issues are fixed), run centralized testing in the unified environment and record results. If anything fails, fix/optimize and re-run.

---

## Step 4: Completion Criteria

- **Both manual review and centralized testing pass** → **Refactoring is complete**.
- If anything fails, fix/optimize and re-review/re-test until everything passes.

---

## Output

Manual testing procedure doc, manual review record, centralized test results. Once all pass, the refactoring workflow is complete.
