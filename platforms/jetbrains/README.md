# JetBrains AI Assistant — Installation Guide

## Installation

Copy `refactoring-workflow.md` in this directory to your project's `.aiassistant/rules/` folder:

```bash
mkdir -p your-project/.aiassistant/rules
cp refactoring-workflow.md your-project/.aiassistant/rules/
```

Or via IDE settings: `Settings → Tools → AI Assistant → Rules → New Project Rules File`

## Trigger

After installation, in AI Assistant chat:

- **Auto-trigger** (default config is Always): rules load on every conversation
- **Manual trigger**: type `@rule:refactoring-workflow` in chat
- **Trigger phrase**: `execute refactor-plan` / `execute refactor-exec` / `execute refactor-ver`

## Notes

- Requires JetBrains IDE (IntelliJ IDEA / WebStorm / GoLand / PyCharm / CLion / Rider, etc.) + AI Assistant plugin
- **Android Studio users**: Android Studio is built on the IntelliJ platform — install the JetBrains AI Assistant plugin and follow the same steps
- The `trigger: always` at the top of the rule file means it applies automatically to every conversation
- To use manual trigger only, change `trigger: always` to `trigger: manual`

## Chinese Version

中文版请访问：[https://github.com/daming311/refactor-flow-skill-zh](https://github.com/daming311/refactor-flow-skill-zh)
