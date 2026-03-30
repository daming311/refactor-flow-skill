---
name: /refactor-exec
id: refactor-exec
category: Workflow
description: Refactoring Phase 2 (Execution): implement changes per migration plan, self-test and archive each step, key unit tests; supports both OpenSpec (opsx) and pure AI + manual archiving modes; corresponds to Skill refactoring-workflow-2-execution
---

Execute **Phase 2: Execution** of the refactoring workflow.

**Corresponding Skill**: `.cursor/skills/refactoring-workflow-2-execution/SKILL.md` (**must be read in full and strictly followed**).

**Prerequisites**: **`/refactor-plan`** is complete; a human-confirmed **migration plan doc** is available (default: `doc/refactor-migration-plan.md` — otherwise specify the path explicitly).

**Input**: Optional — migration plan file path, current change name to process, whether human confirmation is needed before archiving, whether opsx is in use.

**Steps**

1. Read and follow the **refactoring-workflow-2-execution** Skill in full.
2. **Follow the Skill's "Mode Selection" to determine the path**:
   - **With opsx (Path A)**: Use `/opsx-ff` to generate spec docs first; `/opsx-apply` to execute; self-test after each step or batch; archive with `/opsx-archive` per Skill archiving rules.
   - **Without opsx (Path B)**: Implement directly per plan step by step; self-test after each step or batch; write records to `doc/refactor-archive/change-name.md` per Skill archiving rules.
3. Self-test report template: see `refactoring-workflow/references/reference.md`.
4. Complete the **key unit tests & test report** step in the Skill.
5. After the phase, suggest proceeding to **`/refactor-ver`**.

**Output**

- Each change implemented per plan, self-tested, and archived (including self-test reports and archiving notes).
- Unit test report (per Skill / reference template).

**Guardrails**

- Path B must not skip self-testing and archiving on the grounds of "no opsx"; manual archiving docs are Path B's equivalent output.
- If a situation is not covered by the plan, update the migration plan first (confirm with the person if necessary) before continuing.
- Archiving rules strictly follow the Skill (auto-archive vs. requires human confirmation); do not archive "requires human confirmation" changes without human sign-off.
