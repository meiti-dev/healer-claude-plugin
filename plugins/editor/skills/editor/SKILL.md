---
name: editor
description: Use the editor tools to change code in this project instead of the built-in edit tool, sed, heredocs or rewriting whole files. Every edit is checked before it is written, including whether it breaks something the rest of the project still uses.
---

# Edit code with the editor

Change code with `editor_editar`, never with the shell or by rewriting a whole file. It writes all the changes of one call or none of them.

1. Read only what you need: `editor_mapa` lists the definitions of a file with their lines, `editor_leer` reads one of them by name or a line range.
2. Copy each `buscar` exactly from the file. Line endings and trailing spaces do not matter. If it appears more than once, add a neighbouring line or use `ocurrencia`.
3. Put every file of one change in the same call: a rename and the places that use it go together.
4. New files go in `crear`.

# When it stops an edit

Nothing was written. Read the reason and fix the edit:

- **The project still uses what you removed or changed.** It lists every place: "will break" (the same file, or a file that imports it) and "may break" (the same name without an import: check it). Fix those places in the same call. Send `confirmar_dependencias: true` only after you checked each one and the change is intended.
- **Lines removed that do not come back.** If removing them is intended, send `confirmar_borrado: true`.
- **Brackets or syntax.** The edit left something open or a new syntax error. Errors that were already in the file do not block you.

If it stops something that is right, it is a false alarm: tell the user, do not work around it with the shell.

# When something broke

- `editor_historial` lists the edits, latest first. `editor_volver` undoes an edit and every edit after it.
- `editor_culpable` with the command that fails now (`npm test`, `pytest tests/test_api.py`) finds the first edit where it fails.
- `editor_proyectos` shows each project's log: edits written and stopped, rewinds and the files touched most.
