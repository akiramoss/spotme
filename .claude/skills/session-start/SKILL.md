---
name: session-start
description: Arranca o retoma una sesión de SpotMe siguiendo el Session Startup Protocol — recupera el estado real del repo y propone el siguiente paso. Úsalo al empezar, al decir "continuamos", "¿dónde estábamos?" o tras una pausa.
argument-hint: "[objetivo de la sesión, opcional]"
allowed-tools: Bash(git status *), Bash(git branch *), Bash(git log *)
---

# Session Startup Protocol

NO empieces a programar. El primer objetivo es recuperar el estado real del proyecto.

## Estado git en el momento de invocar
- Rama: !`git branch --show-current`
- Cambios: !`git status --short || true`
- Últimos commits: !`git log --oneline -8 || true`

Objetivo indicado por el desarrollador: $ARGUMENTS

## Pasos
1. Lanza el agente `project-state-reviewer` para obtener la línea base (build, tests, Beta y fase).
   Si en esta conversación ya hay un informe reciente y verificado, puedes abreviar.
2. Identifica el tipo de sesión: continuación, feature nueva, bugfix, refactor, testing,
   arquitectura, base de datos, API, infraestructura, documentación, code review o teoría.
   Si el desarrollador no lo dijo, dedúcelo del estado y pregunta para confirmar.
3. Recupera el contexto: último objetivo, último trabajo completado, trabajo en curso, pendiente
   y problemas conocidos (tests rojos, `TODO(human)`, deuda técnica). Planificar no es implementar:
   algo solo está hecho si está en el código y los tests pasan.
4. Si el proyecto no está sano (build rojo, cambios sin commitear de otra tarea, rama incorrecta),
   eso es lo primero a resolver.

## Salida
```
Beta X · Fase Y — <nombre de la fase>
Tipo de sesión:
Último completado:
En curso:
Pendiente:
Salud del proyecto: build ✅/❌, tests …
Siguiente paso propuesto: (uno, concreto)
```
Termina con UNA pregunta al desarrollador para confirmar el objetivo antes de seguir.
