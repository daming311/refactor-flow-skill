# Windsurf — Installation Guide

## Installation

Copy `refactoring-workflow.md` in this directory to your project's `.windsurf/rules/` folder:

```bash
mkdir -p your-project/.windsurf/rules
cp refactoring-workflow.md your-project/.windsurf/rules/
```

## Trigger

After installation, in Cascade say:

- `execute refactor-plan` ← Start planning phase
- `execute refactor-exec` ← Start execution phase
- `execute refactor-ver` ← Start verification phase

## Notes

- Requires Windsurf + Cascade Agent mode
- The rule file is auto-loaded by Cascade (Always mode)
- For global use across all projects, copy to `~/.windsurf/rules/` instead

## Chinese Version

中文版请访问：[https://github.com/daming311/refactor-flow-skill-zh](https://github.com/daming311/refactor-flow-skill-zh)
