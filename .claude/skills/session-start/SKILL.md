---
name: session-start
description: Empieza o retoma una sesión de SpotMe — onboarding (sdlc/onboarding.md), estado real del repo y siguiente paso. Úsalo al empezar, al decir "continuamos" o "¿dónde estábamos?".
argument-hint: "[número de issue u objetivo, opcional]"
allowed-tools: Bash(git status *), Bash(git branch *), Bash(git log *)
---

Rama: !`git branch --show-current`
Cambios: !`git status --short || true`
Últimos commits: !`git log --oneline -5 || true`

Objetivo indicado: $ARGUMENTS

1. Si falta `.onboarding/state.md` o alguna de sus claves, sigue `sdlc/onboarding.md` (O1-O3)
   antes de nada.
2. Lanza el agente `project-state-reviewer`.
3. Si hay issue (la indicada o la de la rama `issue-<n>`), sigue F1-F3 de `sdlc/workflow.md`.
   Si no, propón la siguiente issue sin asignar del hito de la Beta en curso.
4. Responde según A13: estado en dos o tres frases, la issue en la que seguir con qué es, y la
   primera acción concreta. Si hay `TODO(human)` pendientes, recuérdalos (E1 de PROJECT.md).
