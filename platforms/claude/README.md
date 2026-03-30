# Claude — Installation Guide

## Installation

### Claude.ai Projects (Recommended)

Paste the content of `CLAUDE.md` into your Claude Project's **Project Instructions**:

1. Open Claude.ai → Projects → select or create a project
2. Click project settings → Project Instructions
3. Paste the full content of `CLAUDE.md`, then save

### Claude Code (CLI)

Copy `CLAUDE.md` to your project root:

```bash
cp CLAUDE.md your-project/CLAUDE.md
```

## Trigger

- **Claude.ai Projects**: say "execute refactor-plan" in the conversation
- **Claude Code**: CLAUDE.md is auto-loaded — say "execute refactor-plan" directly

## Notes

- Claude.ai Projects has a character limit for Instructions; this file is approximately 11,726 bytes and works within the actual limit
- If content is truncated, prioritize keeping Phase 1 (Planning) intact

## Chinese Version

中文版请访问：[https://github.com/daming311/refactor-flow-skill-zh](https://github.com/daming311/refactor-flow-skill-zh)
