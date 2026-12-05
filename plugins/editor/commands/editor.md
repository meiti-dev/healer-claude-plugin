---
description: What the editor did in this project: edits written and stopped, why it stopped them, rewinds and the files touched most
argument-hint: "[project name or path]"
---

Show the user what the editor did.

1. Call `editor_proyectos`. If "$ARGUMENTS" names a project, pass it as `proyecto`; otherwise use the current project.
2. Call `editor_estadisticas` with `ultimos_frenos: 5`.
3. Give a short report: edits written, edits stopped and the main reasons (above all, uses in the project that an edit would have broken), rewinds, culprits found, and the files touched most. If an edit was stopped by mistake, say which one so it can be reported.
