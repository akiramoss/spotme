---
name: commit
description: Cierra una unidad de trabajo de SpotMe — commit según F9-F11, comprobaciones de F13, revisión de F27 y PR según F14-F15.
argument-hint: "[descripción opcional]"
disable-model-invocation: true
allowed-tools: Bash(git status *), Bash(git diff *), Bash(git branch *), Bash(git log *)
---

Rama: !`git branch --show-current`
Cambios: !`git status --short || true`
Resumen: !`git diff HEAD --stat || true`

Descripción: $ARGUMENTS

1. Si estás en `main`, para: crea o vuelve a la rama de F8.
2. Si queda algún `TODO(human)` en el diff, para y recuérdaselo al desarrollador (E1).
3. Commit según F9-F11 (Conventional Commits en inglés, `Refs:` y `Refs #<n>`), con solo los
   ficheros de la tarea.
4. Antes del push, F13. Antes de abrir el PR, F27 con el agente `code-reviewer` y, si aplica,
   `security-reviewer` (E10).
5. PR según F14 y, con el CI en verde, F15. No fusiones (A1).
