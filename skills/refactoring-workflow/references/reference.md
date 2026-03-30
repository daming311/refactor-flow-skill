# Universal Refactoring Workflow — References & Templates

This file provides: **multi-source feature & technical point discovery** guides, Socratic questioning examples, self-test/unit test/manual test report templates, and manual testing procedure templates — for use by SKILLs or humans directly.

---

## Multi-Source Feature & Technical Point Discovery

Relying solely on "reading code/directories" during planning easily misses features and technical points that only appear in Git history, dependencies, or documentation. The following sources are used to **fill in** the old project analysis and migration plan, reducing omission risk.

### 1. Git History (Strongly Recommended)

Run in the **old project repository** and compare commits, tags, branches with the analysis doc — add any unlisted features or technical points to `doc/refactor-old-project-analysis.md`.

- **Scan commits for features**:  
  `git log --oneline -n 200` or `git log --oneline --all` (adjust based on repo size). Focus on feat/fix/refactor prefixes and business-related descriptions; extract feature modules and technical points.
- **Check tags for versions & milestones**:  
  `git tag -l`, `git show <tag> --no-patch`. Tag names and descriptions often correspond to release features or major capabilities — fill in "core capabilities & boundaries".
- **Branches & merges**:  
  `git branch -a`, review merge records or PR titles of major branches; identify capabilities developed per branch or experimental features.
- **Track changes by path**:  
  `git log --oneline -- <path>` on key directories (e.g., `src/`, main entry, configs) — discover capabilities that once existed or were refactored away.

**Recording suggestion**: Add an "Added via Git History" section in the analysis doc, listing features/technical points found with their sources (e.g., tag name, representative commit).

### 2. Dependencies & Scripts

- **package.json**:  
  Review each `dependencies`, `devDependencies`, and `scripts` entry — infer actual capabilities used (e2e, i18n, theming, analytics, offline, auto-update, native modules, etc.). For unfamiliar packages, note their usage briefly.
- **Build/test/deploy scripts**:  
  Extract environment requirements, build artifacts, and test scope from npm scripts, CI configs, and deploy scripts — fill in "structure" and "tech stack inventory".

### 3. Directory & Naming, Tests & Docs

- **Directory & file naming**:  
  Check business semantics in directory tree and file names (e.g., offline, payment, sync, admin, plugin) against "core capabilities & boundaries".
- **Tests & docs**:  
  Existing unit/e2e test cases, README, design/requirements docs, CHANGELOG — extract feature lists and constraints, merge into the analysis doc.

### 4. Completeness Check Timing

- **Step 1 old project analysis**: Run multi-source discovery (including Git history) immediately after completing the basic analysis; merge results into the analysis doc.
- **Step 3 before drafting the migration plan**: Run another **completeness check** using Git history and dependencies/scripts; add newly discovered items to the analysis doc before writing the migration plan.

---

## Interface Naming Consistency & Multi-Client Contracts

When desktop, PC, H5, and other **clients share the same backend or the same set of interfaces/events**, renaming an API, event name, route, or IPC channel during migration can break other clients. Planning and execution phases must explicitly ensure **interface naming consistency**.

### What to Do During Analysis

- **List multi-client shared contracts**: HTTP/API paths and parameter names, custom event names, IPC channel names, route paths, local storage keys — anything referenced by multiple clients goes into an "API/event list".
- **Separate section in the old project analysis doc**: E.g., "Multi-Client Shared APIs & Events", annotated with callers (PC/H5/desktop/server) for reference during migration and execution.

### Conventions in New Project Standards & Migration Plan

- **Naming consistency principle**: After migration, externally exposed interface names, event names, routes, etc. **remain consistent with existing contracts**, unless a breaking change is explicitly agreed with the requirements owner and all callers are updated.
- **Migration plan must include** (multi-client scenarios): "Before/after interface/event naming comparison" or "contracts that must not change"; each step involving interface/event changes must include "multi-client calls still work" as an acceptance criterion or regression case.

### Socratic Questioning Examples (Multi-Client / Interfaces)

- "Which interfaces, events, or routes are currently shared across PC/H5/desktop? Must their names remain unchanged during migration?"
- "If a particular API must be renamed during migration, who is responsible for updating all callers? Should this be written into the plan?"

---

## Refactoring Goals (Optimization, Maintainability, Performance)

Refactoring is typically driven by **optimization, maintainability, performance improvement, and standard unification**. Explicitly confirming "refactoring goals" during planning and linking them to the migration plan makes acceptance and traceability easier.

### Suggested Goal Types for the Initial Draft

- **Maintainability**: Clear structure, single responsibility, easy to extend and debug.
- **Performance**: Faster startup/loading, smaller bundle size, lower runtime resource usage.
- **Architecture/tech optimization**: Tech stack upgrade, dependency reduction, simplified build and deployment.
- **Standards & consistency**: Code style, directory conventions, unified interface contracts (including multi-client naming consistency).

### Relationship with New Project Standards & Migration Plan

- **New project standards**: Under "core requirements" or a dedicated "refactoring goals" section, the requirements owner selects or adds goals for this refactoring.
- **Migration plan**: Each change in the change list may be tagged with its primary goal (e.g., "Step 2: state migration → goal: maintainability, standardization") for alignment during execution and checking "whether expected value was achieved" during acceptance.

### Socratic Questioning Examples (Refactoring Goals)

- "What is the main problem this refactoring aims to solve? Maintenance cost, performance, or tech debt/standards?"
- "Beyond keeping features intact, are there areas you want to 'noticeably improve' (e.g., startup speed, bundle size, code readability)? Should these be written into the plan and verified during acceptance?"

---

## Socratic Questioning & Migration Plan Confirmation

> Used in **Phase 1 (Planning) Step 3.2** (confirming the migration plan with the requirements owner).

Goal: Through consecutive, targeted questions, help the requirements owner clarify scope, priorities, acceptance criteria, and exceptions — preventing omissions or misaligned understanding in the plan.

### Principles

- Focus on one topic at a time (e.g., scope, order, acceptance, risks).
- Use "what / why / what if..." to drive specificity — avoid vague "do it well".
- Briefly summarize each conclusion and ask for confirmation before writing it into the plan.

### Question Examples by Stage

**1. Scope & Boundaries**

- "What capabilities must be included in this refactoring? Is there anything that can be deferred?"
- "Are there any externally committed APIs or behaviors that must be 100% preserved? If so, please list them."
- "Are there any modules or dependencies explicitly not being migrated, only kept as-is? Where is the boundary?"

**2. Order & Dependencies**

- "Do you prefer migrating infrastructure first (build/routing/state) or a specific business line? Why?"
- "Are there steps that must be completed before something else? Are there blocks that can be done in parallel?"
- "If an interim release is needed mid-migration, which capabilities must be available?"

**3. Acceptance & Quality**

- "For each migration step, how would you define 'pass'? Self-test is enough, or do you need to manually verify it yourself?"
- "Which features or paths are 'critical paths' that require a human walkthrough before you feel confident?"
- "Are there existing tests (cases/scripts) that must be preserved or migrated first? Are there coverage requirements?"

**4. Risks & Rollback**

- "What are you most worried about going wrong during migration (performance, compatibility, data, security)? How can we validate this early?"
- "If a step fails acceptance, is it 'stop and fix' or 'roll back first then fix'? Who makes the rollback decision?"
- "Are there hard constraints on compatibility/runtime (e.g., minimum OS, browser)? Should these be written into the plan?"

**5. Wrap-Up & Completion**

- "When the full migration is complete, what does 'done' mean? Beyond features working, are there documentation, monitoring, or release process requirements?"
- "Who should execute and sign off on the manual testing procedure? Who defines the centralized test scope?"

### Recording Suggestions

- Add a "Confirmation Record" section in the migration plan: record the conclusion, confirmer, and date for each topic.
- For decisions with disagreement, write "final decision + reason" for future traceability.

---

## New Project Standards Confirmation — Socratic Questioning Examples (By Topic, for Flexible Use)

> Used in **Phase 1 (Planning) Step 2** (Socratic multi-round confirmation of new project standards).

Use during the multi-round confirmation of "new project standards" in Phase 1. Questions are organized **by topic** — **no fixed order or round count**: choose topics to clarify based on conversation progress; multiple rounds may focus on the same type of question; one round may cover multiple small points — continue until the person confirms "no additions, no questions".

**Tech Stack & Conventions**

- "Does the current tech stack draft (framework, language, build, etc.) match your expectations? Are there options that must be adopted or explicitly prohibited?"
- "Do the directory/module conventions (e.g., src structure, config paths) support future collaboration and deployment? What needs to be added or removed?"
- "For coding and collaboration standards (naming, types, error handling) — are there existing team standards that must be aligned? Please specify."

**Scope & Boundaries**

- "What capabilities must be included in this refactoring? Is there anything that can be deferred or excluded from this phase?"
- "Are there externally committed APIs or behaviors that must be 100% preserved? If so, please list them."
- "Are there modules or dependencies explicitly not being migrated, only kept as-is? Where is the boundary?"

**Additions to & Removals from the Draft**

- "Beyond the draft, are there additional requirements to add (e.g., security, monitoring, documentation, release process)? Please list them."
- "Are there parts of the draft that should be removed or de-emphasized? E.g., a standard or technical point that doesn't apply for now."
- "If multi-client support or capability expansion is needed in the future, should the current standards reserve space or add notes?"

**Compatibility, Version, Performance, etc.**

- "What are the specific requirements for compatibility/runtime (e.g., minimum OS, browser version)? Should these be written into the standards?"
- "Is there a clear preference for version/dependency locking strategy (e.g., pin major versions, allow minor)?"
- "Are there hard performance or bundle size targets (e.g., initial bundle size, startup time)? If not, is 'TBD during migration' acceptable?"

**Interfaces & Multi-Client (PC/H5/Desktop etc.)**

- "Which interfaces, events, or routes are currently shared across multiple clients? Must naming remain consistent during migration?"
- "If a particular API or event must be renamed, who is responsible for updating all callers? Should the standards specify 'no unauthorized contract changes'?"

**Refactoring Goals (Optimization, Maintainability, Performance)**

- "What is the main problem this refactoring aims to solve? Maintenance cost, performance, tech debt, or standards unification?"
- "Beyond keeping features intact, are there areas you want to 'noticeably improve' (e.g., startup speed, bundle size, readability)? Should these be written into the standards and mapped to specific changes in the plan?"

**Wrap-Up Confirmation**

- "For the conclusions already written into the standards, are there any corrections or additions? If none, please reply 'no additions, no questions' to proceed to the migration plan."

---

## Self-Test Report Template

Used after each step or batch of parallel migration tasks — for self-test records and archiving decisions.

```markdown
# Self-Test Report — [Change Name / change-id]

- **Date**: YYYY-MM-DD
- **Change scope**: (brief description of this step's changes)
- **Requires human confirmation before archiving**: Yes / No

## Test Environment

- OS / Runtime:
- Build/run command:

## Test Cases & Results

| # | Scenario / Case Description | Expected Result | Actual Result | Pass/Fail |
|---|-----------------------------|-----------------|---------------|-----------|
| 1 | …                           | …               | …             | Pass/Fail |
| 2 | …                           | …               | …             | Pass/Fail |

## Failed Cases (if any)

- Case X: Failure reason, reproduction steps, log or screenshot reference.

## Conclusion & Archiving

- Self-test conclusion: All passed / Partial failures (fix and re-test required).
- Archiving plan: Auto-archived / Pending human confirmation before archiving.
```

---

## Unit Test Report Template

Used in Phase 2 (Execution) Step 3: after key unit tests are complete.

```markdown
# Unit Test Report — [Project / Phase Name]

- **Date**: YYYY-MM-DD
- **Run command**: (e.g., `npm run test` / `pnpm test`)
- **Environment**: Node version, test framework, etc.

## Coverage Summary

- Modules/directories covered: (list or brief description)
- Key components/state/contracts: (list and note whether covered)

## Test Results

- Total cases:
- Passed:
- Failed:
- Skipped:
- Pass rate:

## Failed Cases (if any)

| Case / Description | Failure Reason | Recommendation |
|--------------------|----------------|----------------|
| …                  | …              | …              |

## Conclusion

- Met expected coverage/pass rate: Yes / No
- Next steps: (e.g., add unit tests for a module, fix failing cases)
```

---

## Manual Testing Procedure Template

Used in Phase 3 (Verification) Step 1: a manual testing checklist for the requirements owner or designated reviewer.

```markdown
# Manual Testing Procedure — [Project / Refactoring Name]

- **Version / Build**:
- **Target Environment**: (e.g., OS, browser, required configuration)
- **Executor**: __________   **Execution Date**: __________

## I. Environment Setup

- [ ] Install/build steps completed
- [ ] Required accounts, data, and configuration prepared
- [ ] Known dependent services ready

## II. Test Scenarios & Steps

### Scenario 1: [Name]

- **Purpose**: (one sentence)
- **Steps**:
  1. …
  2. …
- **Expected Result**:
- **Actual Result**: (filled by executor)
- **Pass / Fail**:

### Scenario 2: [Name]

(same structure as above)

## III. Pass Criteria

- All scenarios "Pass" → this procedure passes; any "Fail" requires recording the issue and fixing before re-testing.

## IV. Sign-Off & Notes

- Executor sign-off: __________
- Issues & notes: (optional)
```

---

## Manual Testing Procedure (Concise Version — for AI Generation Reference)

If AI generates an initial draft of the "manual testing procedure" based on the migration plan, it may include the following structure for the requirements owner to adjust:

1. **Environment setup**: Build artifacts, run commands, required configuration and data.
2. **Critical paths**: Login/auth, core business main flow, features directly related to this migration.
3. **Regression items**: Sample checks on modules likely affected by migration (routing, state, requests, local storage, etc.).
4. **Compatibility**: Minimum OS/browser, resolution, permissions, etc. (if specified in the plan).
5. **Pass criteria**: All items pass → procedure passes; any fail requires recording the issue and fixing before re-testing.
