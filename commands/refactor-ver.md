---
name: /refactor-ver
id: refactor-ver
category: Workflow
description: Refactoring Phase 3 (Verification): manual testing procedure, manual review, centralized testing — refactoring is complete when all pass; corresponds to Skill refactoring-workflow-3-verification
---

Execute **Phase 3: Verification** of the refactoring workflow.

**Corresponding Skill**: `.cursor/skills/refactoring-workflow-3-verification/SKILL.md` (**must be read in full and strictly followed**).

**Prerequisites**: **`/refactor-exec`** is complete (migration implemented per plan, self-testing/archiving and key unit tests done).

**Input**: Optional — migration plan path, test environment description, whether partial review results already exist.

**Steps**

1. Read and follow the **refactoring-workflow-3-verification** Skill in full.
2. **Output the manual testing procedure doc** (template: see `refactoring-workflow/references/reference.md`).
3. Guide the **manual review** and record results; fix and re-review if anything fails.
4. Run **centralized testing** in a unified environment and record results; fix and re-run if anything fails.
5. Announce **refactoring complete** only when the completion conditions in the Skill are met.

**Output**

- Manual testing procedure doc, manual review record, centralized test results.

**Guardrails**

- Do not declare refactoring acceptance passed without completing both manual review and centralized testing (or without closing the fix loop).
- The test scope and "centralized testing" definition follow the Skill — do not conflate with individual developer local self-testing.
- Do not sign off or conclude on behalf of the requirements owner during manual review; clearly record "who, when, result".
