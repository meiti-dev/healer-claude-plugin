# editor

A code editor for AI agents, as a Claude Code plugin. It runs [@meiti/editor](https://www.npmjs.com/package/@meiti/editor) on your machine.

Every edit is checked before it is written: the anchor is there once, brackets still close, there is no new syntax error, no lines are removed by mistake, and nothing that other files still use disappears in silence. If an edit removes, renames or changes a function, variable, class, type, export, CSS class, id or JSON key that the project still uses, it stops and lists every place.

Every edit is recorded and can be undone. `editor_culpable` finds the edit that broke a command. `editor_proyectos` keeps a log per project.

Nothing leaves your machine.

```bash
/plugin marketplace add meiti-dev/healer-claude-plugin
/plugin install editor@meiti
```
