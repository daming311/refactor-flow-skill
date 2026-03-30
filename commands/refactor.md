---
name: /refactor
id: refactor
category: Workflow
description: Universal Refactoring Workflow overview (three phases: Planning / Execution / Verification); corresponds to Skill refactoring-workflow
---

Execute the **Universal Refactoring Workflow** entry overview; the complete rules are defined in the Skill.

**Corresponding Skill**: `.cursor/skills/refactoring-workflow/SKILL.md` (**must be read in full and strictly followed**).

**Input**: The argument after `/refactor` may be empty, or briefly describe the current phase, project name, or blocker.

**Steps**

1. **Read the Skill**  
   Use the Read tool to open and follow `.cursor/skills/refactoring-workflow/SKILL.md`.

2. **Align on phase**  
   Based on the conversation and repository state, determine which phase the user is in — "Planning / Execution / Verification"; if not started, default to explaining from the Planning phase.

3. **Point to the specific command**  
   Per the table in the Skill, inform the user which Cursor command to use for the next phase:
   - Phase 1 Planning → **`/refactor-plan`**
   - Phase 2 Execution → **`/refactor-exec`**
   - Phase 3 Verification → **`/refactor-ver`**

4. **Scope of this turn**  
   The overview command **does not replace** step-by-step execution of each phase Skill; if the user has already decided on a specific phase, suggest running the corresponding sub-command and work under its guidance.

**Output**

- Three-phase order, primary output per phase (briefly paraphrased from the Skill table).
- Recommended next command and sub-command explanation.
- If applicable: natural pause point (human confirmation required before entering the next phase).

**Guardrails**

- Do not bypass Skill constraints (execution phase must follow Path A (opsx workflow) or Path B (pure AI + manual archiving); both paths require complete self-testing and archiving — do not skip self-testing and archiving and modify business code directly).
- Do not summarize the workflow from memory without reading the Skill first.
- Detailed steps, template paths per phase follow the respective phase Skill and `refactoring-workflow/references/reference.md`.
