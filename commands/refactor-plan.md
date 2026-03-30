---
name: /refactor-plan
id: refactor-plan
category: Workflow
description: Refactoring Phase 1 (Planning): old project analysis, new project standards confirmation, migration plan; corresponds to Skill refactoring-workflow-1-planning
---

Execute **Phase 1: Planning** of the refactoring workflow.

**Corresponding Skill**: `.cursor/skills/refactoring-workflow-1-planning/SKILL.md` (**must be read in full and strictly followed**). Templates and multi-source discovery details are in `.cursor/skills/refactoring-workflow/references/reference.md`.

**Input**: Optional — old project path, existing doc paths, requirements owner's concerns, whether multi-client/dual-client, etc.

**Steps**

1. Read and follow the **refactoring-workflow-1-planning** Skill in full.
2. Execute in Skill order: **old project analysis** (with multi-source discovery) → **new project standards** (Socratic multi-round confirmation, at least 3 rounds until the person explicitly says "no additions, no questions") → **migration plan** (completeness check before drafting).
3. Output paths and naming follow the Skill (e.g., `doc/refactor-old-project-analysis.md`, `doc/refactor-new-project-standards.md`, `doc/refactor-migration-plan.md`); if the user specifies different paths, fix them in the conversation and note them in the docs.
4. The end of the phase is a **natural pause point**: confirm with the requirements owner before suggesting **`/refactor-exec`**.

**Output**

- Human-confirmed **new project standards doc** and **migration plan doc** (with key points, risks, complete AI/OpenSpec prompts, etc., per Skill requirements).
- Brief note that the next phase should use **`/refactor-exec`**, and that the migration plan doc is the required input.

**Guardrails**

- Do not proceed to finalize the migration plan until the Step 2 end condition is met (person explicitly confirms standards).
- Multi-client/dual-client projects must cover interface and contract consistency; do not skip the multi-source discovery required by the Skill.
- Do not fill in Socratic confirmation answers on behalf of the requirements owner; explicitly wait for the person's reply at pause points.
