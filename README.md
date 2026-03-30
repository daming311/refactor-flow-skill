# Universal Refactoring Workflow

> **中文版**: [https://github.com/daming311/refactor-flow-skill-zh](https://github.com/daming311/refactor-flow-skill-zh)

A three-phase AI-assisted refactoring workflow for any codebase. Supports **Cursor, VS Code Copilot, Windsurf, JetBrains AI Assistant, Claude, Zed, and Neovim**.

![License](https://img.shields.io/badge/license-MIT-blue.svg)
![Platforms](https://img.shields.io/badge/platforms-Cursor%20%7C%20VSCode%20%7C%20Windsurf%20%7C%20JetBrains%20%7C%20Claude%20%7C%20Zed%20%7C%20Neovim-brightgreen)

---

## Features

- **Three-phase closed loop**: Planning → Execution → Verification. Each phase is independent and can be paused between phases.
- **Anti-omission mechanism**: Dual completeness checks (multi-source discovery + pre-plan check) to minimize missed features or modules.
- **Clear human-AI boundaries**: Every step has an end condition and completion signal — the AI never makes decisions on behalf of humans.
- **Socratic confirmation**: At least 3 interactive rounds during planning to prevent misalignment between the plan and requirements.
- **opsx optional**: Execution phase supports OpenSpec (opsx) structured workflow, or pure AI + manual Markdown archiving — both achieve the same result.
- **Multi-platform, out of the box**: One workflow logic, 7 platforms supported, each with dedicated installation instructions.

---

## Quick Start

Choose your platform, install, then say "execute refactor-plan" to begin.

| Platform | One-line Install | Details |
|----------|-----------------|---------|
| **Cursor** | `cp -r skills/ commands/ your-project/.cursor/` | Use `/refactor-plan` command |
| **VS Code Copilot** | `cp platforms/vscode/refactoring-workflow.instructions.md your-project/.github/instructions/` | [platforms/vscode/README.md](platforms/vscode/README.md) |
| **Windsurf** | `cp platforms/windsurf/refactoring-workflow.md your-project/.windsurf/rules/` | [platforms/windsurf/README.md](platforms/windsurf/README.md) |
| **JetBrains AI** | `cp platforms/jetbrains/refactoring-workflow.md your-project/.aiassistant/rules/` | [platforms/jetbrains/README.md](platforms/jetbrains/README.md) (incl. Android Studio) |
| **Claude** | Paste `platforms/claude/CLAUDE.md` into Project Instructions | [platforms/claude/README.md](platforms/claude/README.md) |
| **Zed** | Paste into `Settings → Assistant → System Prompt` | Reuse `platforms/claude/CLAUDE.md` |
| **Neovim / Vim** | Configure in your AI plugin's `system_prompt` | Reuse `platforms/claude/CLAUDE.md` |

---

## Three Phases

| Phase | Primary Output |
|-------|----------------|
| **Phase 1: Planning** | Old project analysis doc (with multi-source discovery), human-confirmed new project standards doc, migration plan doc (with complete AI prompts) |
| **Phase 2: Execution** | Change-by-change implementation, self-testing & archiving, unit test report. Supports opsx or pure AI + manual archiving |
| **Phase 3: Verification** | Manual testing procedure doc, manual review record, centralized test results |

Each phase ends at a natural pause point. Confirm with your team before proceeding to the next phase.

---

## Repository Structure

```
.
├── skills/                                        # Cursor version (full feature set)
│   ├── refactoring-workflow/                      # Overview Skill + entry point
│   │   └── references/
│   │       └── reference.md                       # Templates & references
│   ├── refactoring-workflow-1-planning/           # Phase 1: Planning Skill
│   │   └── SKILL.md
│   ├── refactoring-workflow-2-execution/          # Phase 2: Execution Skill (opsx / pure AI dual path)
│   │   └── SKILL.md
│   └── refactoring-workflow-3-verification/       # Phase 3: Verification Skill
│       └── SKILL.md
├── commands/                                      # Cursor quick commands
│   ├── refactor.md
│   ├── refactor-plan.md
│   ├── refactor-exec.md
│   └── refactor-ver.md
└── platforms/                                     # Multi-platform versions (fully inlined, no cross-file dependencies)
    ├── vscode/                                    # VS Code Copilot → .github/instructions/
    ├── windsurf/                                  # Windsurf Cascade → .windsurf/rules/
    ├── jetbrains/                                 # JetBrains AI Assistant → .aiassistant/rules/
    └── claude/                                    # Claude.ai / Claude Code / Zed / Neovim (universal paste version)
```

---

## About OpenSpec (opsx)

The execution phase supports two modes — the AI will ask which path to take at the start:

- **With opsx**: Uses OpenSpec workflow (proposal → tasks → specs → apply → archive) for structured archiving and team consistency.
- **Without opsx**: Uses pure AI + manual Markdown archiving — achieves the same "record what was done" and "traceability" goals.

Both paths are equivalent in outcome. opsx is not required.

---

## License

MIT
