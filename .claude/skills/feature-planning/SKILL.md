---
name: feature-planning
description: Planifica una issue de SpotMe antes de escribir código — tabla de criterios de F5, requisitos y ADR según sdlc/docs.md y el Plan publicado en la issue (F6). Úsalo al empezar una issue, una fase o una Beta.
argument-hint: "[número de issue]"
---

Issue: $ARGUMENTS

1. Lee `sdlc/workflow.md` y `sdlc/planning.md` (si existe), y la issue con F2.
2. Haz F5: qué existe ya, qué se pide y la tabla de criterios.
3. Si la issue necesita requisitos o contratos que no existen, redáctalos según `sdlc/docs.md`
   (D14-D17 para requisitos, D11-D13 para ADR, C1 para contratos) en un PR `docs` o en la rama de
   la issue (F10). Un ADR solo si el desarrollador tomó la decisión (D11).
4. Modo aprendizaje (E1 de PROJECT.md): en las decisiones de diseño abiertas, pregunta primero al
   desarrollador qué haría y por qué; incorpora su respuesta al Plan.
5. Publica el Plan en la issue (F6, F20) con el reparto por fase de E6-E8: qué piezas escribe el
   desarrollador (`TODO(human)`), qué tests de T6 van primero y qué commits salen.
