# VS Code Copilot — Installation Guide

## Installation

Copy the `.instructions.md` file in this directory to your project's `.github/instructions/` folder:

```bash
mkdir -p your-project/.github/instructions
cp refactoring-workflow.instructions.md your-project/.github/instructions/
```

## Trigger

After installation, in Copilot Chat say:

- `execute refactor-plan` ← Start planning phase
- `execute refactor-exec` ← Start execution phase
- `execute refactor-ver` ← Start verification phase

## Notes

- Requires VS Code + GitHub Copilot (with Agent mode)
- The file applies globally to all `**` files by default
- To restrict to specific file types, modify the `applyTo` field at the top of the file

## Chinese Version

中文版请访问：[https://github.com/daming311/refactor-flow-skill-zh](https://github.com/daming311/refactor-flow-skill-zh)
