---
name: feature-planning
description: Planifica una funcionalidad de SpotMe antes de escribir código — requisitos, modelo, diseño, ADRs y plan por fases (esqueleto Java → Spring → refinamiento). Úsalo al empezar una Beta o una feature nueva, o cuando haya que tomar una decisión de diseño.
argument-hint: "[feature, p. ej. 'Beta 4 spot CRUD']"
---

# Feature planning — $ARGUMENTS

Ciclo: UNDERSTAND → ANALYZE → MODEL → DESIGN → PLAN. Aquí NO se escribe código de producción.
Esto es una conversación de diseño con el desarrollador: pregunta, deja que razone, y solo
después confirma o corrige.

## 1. Understand
- Confirma la Beta y que la feature está en su alcance (tabla de CLAUDE.md, `scope-protection`).
- Si no hay informe de estado reciente, usa el agente `project-state-reviewer`.
- Pregunta lo que falte: actores, casos de uso, reglas de negocio, qué NO entra.

## 2. Analyze
- Casos de uso con camino feliz y errores (validación 400, no autenticado 401, ajeno 403/404,
  no existe 404, conflicto 409).
- Impacto en lo existente: entidades, migraciones, seguridad, tests.

## 3. Model
- Qué conceptos son clases/records/enums y cuáles no (no todo concepto es una entidad).
- Responsabilidades por capa (controller / service / domain / repository / dto).
- Pregunta al desarrollador antes de proponer: "¿dónde debería vivir la comprobación de ownership?".

## 4. Design
- Contrato REST (método, ruta bajo `/api/v1`, request/response DTO, códigos de estado).
- Para cada decisión con alternativas reales, redacta un ADR con `adr-template.md` en
  `docs/adr/NNNN-<titulo-kebab>.md` (numeración correlativa).
- Diagramas como código (Mermaid) en `docs/architecture/` si aportan.

## 5. Plan
Escribe la spec con `spec-template.md` en `docs/specs/beta-<N>-<feature>.md`, incluyendo el plan
dividido en las tres fases de `.claude/rules/beta-phases.md`: qué clases/métodos en Fase 1, qué
anotaciones/migraciones/tests en Fase 2, qué refinamientos candidatos en Fase 3, y los commits
previstos por fase. Marca qué piezas escribirá el desarrollador (las de decisión de diseño).

Termina mostrando un resumen y pidiendo confirmación antes de empezar la Fase 1.
Commit de la documentación: `docs(<scope>): add spec for ...` en una rama `docs/` o en la rama de la feature.
