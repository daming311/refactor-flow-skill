---
name: refactoring-workflow
description: Universal Refactoring Workflow overview — three phases: Planning (refactor-plan), Execution (refactor-exec), Verification (refactor-ver). Execution phase supports both OpenSpec (opsx) and pure AI + manual archiving modes. Cursor commands: /refactor (overview), /refactor-plan, /refactor-exec, /refactor-ver.
---

# Universal Refactoring Workflow (Overview)

Applicable to any project refactoring. Executed in **three phases**; each phase is an independent workflow that can be invoked separately, with a natural "pause/resume" point between phases (proceed to the next phase only after human confirmation).

---

## Three Phases & Entry Commands

| Phase | Entry | Primary Output |
|-------|-------|----------------|
| **Phase 1: Planning** | **`/refactor-plan`** or say "refactor-plan" | Old project analysis doc (with **multi-source discovery**, **API/contract list** for multi-client projects), human-confirmed new project standards doc (with **refactoring goals**, **interface naming consistency** conventions), migration plan doc (with key points, risks, complete AI/OpenSpec prompts); includes **completeness check** before finalizing the plan |
| **Phase 2: Execution** | **`/refactor-exec`** or say "refactor-exec" | Change-by-change implementation per migration plan, per-step self-testing and archiving, unit test report; standardized and traceable. Supports two modes: **with opsx** uses OpenSpec (opsx 1.0) workflow; **without opsx** uses pure AI + manual Markdown archiving, with equivalent results |
| **Phase 3: Verification** | **`/refactor-ver`** or say "refactor-ver" | Manual testing procedure doc, manual review record, centralized test results; refactoring is complete when all pass |

---

## Execution Order & Pause/Resume

1. **Start with Phase 1 (Planning)**: Run **`/refactor-plan`** or say "refactor-plan" / "execute refactor-plan". The planning phase includes **multi-source discovery**, **API/contract list for multi-client projects**, and a **completeness check before generating the migration plan**, to identify all features and technical points and prevent multi-client call failures. It also ensures **interface naming consistency** so that contracts are not broken after migration. Upon completion, new project standards and a migration plan are produced; **this is a natural pause point** — confirm with the requirements owner before proceeding.
2. **Then Phase 2 (Execution)**: Run **`/refactor-exec`** or say "refactor-exec" / "execute refactor-exec", using the Phase 1 migration plan doc as input. **Execution supports two modes** (auto-detected in the Skill): projects with opsx use the OpenSpec workflow; projects without opsx use pure AI + manual archiving — both achieve archiving and standardization goals. Upon completion, **this is a natural pause point** — confirm results before proceeding to verification.
3. **Finally Phase 3 (Verification)**: Run **`/refactor-ver`** or say "refactor-ver" / "execute refactor-ver". **Refactoring is complete** when both manual review and centralized tests pass.

Overview entry: Run **`/refactor`** to align on the three-phase description (corresponding to this Skill).

---

## Human's Role (Summary)

- **Planning phase**: Confirm new project standards (tech stack, core requirements, etc.) and migration plan (scope, order, acceptance criteria, complete prompts).
- **Execution phase**: Review and test changes flagged as "requires human confirmation"; update the plan if scope or order needs adjustment.
- **Verification phase**: Execute the manual testing procedure, confirm pass, and raise fixes or optimizations based on results.

---

## Additional Resources

- **References & templates** (multi-source feature discovery, interface naming consistency, refactoring goals, Socratic questioning, self-test/unit test/manual test report templates): See [references/reference.md](references/reference.md) in this directory (**actively read this file when you need templates or reference material**).
- **Detailed steps per phase**: See **`/refactor-plan`**, **`/refactor-exec`**, **`/refactor-ver`** corresponding Skills (directories: `refactoring-workflow-1-planning`, `refactoring-workflow-2-execution`, `refactoring-workflow-3-verification`).
