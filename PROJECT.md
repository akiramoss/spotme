# SpotMe — datos del proyecto

Las reglas generales están en AGENTS.md y `sdlc/`. Este fichero da los datos que esas reglas
piden y las excepciones propias de SpotMe (§6): cada una sustituye solo a la regla que cita.

## 1. Repositorio

- Repo: `akiramoss/spotme`. Rama principal: `main`.
- Qué es SpotMe y sus principios: `docs/vision.md`.
- Hitos: uno por Beta, llamado `Beta <N>` (§6.2).

## 2. Comandos

- Comprobación del toolchain: `java -version` (JDK 25), `./mvnw -v` (en Windows `.\mvnw.cmd -v`) y `docker info` (Testcontainers necesita Docker).
- Suite completa: `./mvnw -B clean verify`. El CI (`.github/workflows/ci.yml`) ejecuta la misma suite en cada PR y en `main`.
- Un test: `./mvnw test -Dtest=<Clase>`.
- Arrancar en local: `./mvnw spring-boot:run` con PostgreSQL en el contenedor Docker `spotme-postgres` (puerto 5432, base `spotme`, usuario `spotme_user`) y las variables `DB_PASSWORD` y `JWT_SECRET` (`JWT_SECRET` de 32 bytes como mínimo).

## 3. Idiomas

- Chat, docs del proyecto (visión, glosario, requisitos, ADR, ideas, este fichero), issues y PRs: español.
- Código, identificadores, nombres de fichero de código, nombres de test y commits (asunto y cuerpo): inglés.
- Nombres de fichero de docs: kebab-case en español. IDs: `REQ-<DOM>-<NNN>`, `DEC-<DOM>-<NNN>`, `IDEA-<NNN>` (sdlc/docs.md, sdlc/ideas.md).

## 4. Dónde vive cada cosa

| Qué | Dónde |
| :-- | :-- |
| Visión | `docs/vision.md` |
| Glosario | `docs/glossary.md` |
| Requisitos | `docs/requirements/<dominio>.md`, un fichero por dominio (D16) |
| ADR | `docs/adr/DEC-<DOM>-<NNN>-<titulo-kebab>.md` (D12) |
| Ideas | `docs/ideas/unrefined/` y `docs/ideas/refined/` |
| Diagramas | `docs/architecture/`, como código (Mermaid) |
| Constantes ajustables (C7) | `src/main/resources/application.properties`, leídas con `@ConfigurationProperties` o `@Value` |
| Esquema de base de datos | Migraciones Flyway en `src/main/resources/db/migration/` |

## 5. Stack y herramientas (C21)

- Java 25, Spring Boot 4.1 (Spring Framework 7), Maven con wrapper.
- Spring Web MVC, Spring Data JPA con Hibernate, Spring Security, Bean Validation, Jackson 3 (`tools.jackson`).
- PostgreSQL 17 y Flyway; Hibernate solo valida el esquema (`ddl-auto=validate`, `open-in-view=false`).
- JWT con jjwt.
- Tests: JUnit 6 (Jupiter), Mockito (`@MockitoBean` en slices de Spring), AssertJ, Testcontainers con `postgres:17`. El ID de requisito de T2 va en `@DisplayName`, porque Java no admite guiones en nombres de método.
- Lombok y MapStruct: solo cuando eliminan boilerplate repetido real (C21); qué se permite en cada fase lo dice §6.2.
- Arquitectura en capas por feature: paquetes `com.spotme.<feature>` con `controller`, `service`, `domain`, `repository`, `dto`. Un controlador no usa repositorios: pasa por su servicio. Las entidades JPA no salen del servicio: la API expone DTOs (`record`).
- Migraciones: un cambio de esquema es una migración nueva `V<N+1>__<descripcion_snake_case>.sql`; una migración ya publicada en `main` no se edita.
- Secretos (`JWT_SECRET`, `DB_PASSWORD`) solo por variable de entorno (C20).

## 6. Excepciones de SpotMe

SpotMe es también un proyecto de aprendizaje: el desarrollador tiene que entender cada decisión.

### 6.1 Modo aprendizaje

- **E1.** Excepción a A17 y F6 para el código: antes de escribir una pieza con decisión de diseño (una regla de negocio, dónde vive una lógica, el manejo de un error, una estructura de datos con más de una opción válida), pregunta primero al desarrollador qué haría, evalúa su respuesta y solo después confirma o corrige. Esa pieza la escribe él: déjala marcada con `// TODO(human)` y explica qué escribir y qué sopesar. El andamiaje rutinario y los tests de T6 los escribes tú. No commitees mientras quede un `TODO(human)`: así cada commit compila y pasa la suite (F13).
- **E2.** Al dar un paso de implementación, responde en este orden: objetivo, concepto nuevo, decisión técnica con alternativas, pasos, código, explicación de lo no obvio, tests, commit, ejercicio para el desarrollador y siguiente paso; marca «no aplica» en lo que no aplique. El resto de respuestas sigue A13. Empieza con la Beta y la fase, p. ej. `Beta 4 · Fase 1 — Esqueleto`.
- **E3.** Un término técnico en inglés se explica la primera vez que sale en la sesión.
- **E4.** Al revisar código del desarrollador, clasifica cada hallazgo como 🔴 Critical, 🟠 Important, 🟡 Improvement o 🟢 Good practice y explica el porqué antes del cambio propuesto; no reescribas su código sin que lo pida.

### 6.2 Betas y fases

- **E5.** Cada Beta es un hito `Beta <N>` y se construye en tres fases, cada una una issue de ese hito, bloqueada por la anterior. No se salta ni se fusiona una fase salvo que el desarrollador lo pida.
- **E6.** Fase 1, esqueleto en Java puro: clases, interfaces, records, enums, firmas, cuerpos con `if`, `for`, `while` y `switch`, excepciones propias e inyección manual por constructor. En el código nuevo no hay anotaciones de Spring ni de JPA, Lombok, MapStruct, lambdas, streams ni method references. El código de Betas anteriores no se reescribe. Los tests de T6 son unit tests sin contexto de Spring.
- **E7.** Fase 2, integración con Spring: estereotipos e inyección, mapeos JPA con su migración, Bean Validation, reglas de seguridad, transacciones y manejo de errores; tests de integración con Testcontainers y `@WebMvcTest`. Por cada anotación nueva, explica qué hace ahora el framework que en Fase 1 se hacía a mano. Si el framework obliga a cambiar el esqueleto, dilo y explica por qué.
- **E8.** Fase 3, refinamiento: lambdas, streams, `Optional`, estructuras de datos más adecuadas, duplicación y nombres. No cambia comportamiento: los tests pasan sin cambiar sus aserciones (C22). Cada refactor indica antes, después y por qué. Una optimización necesita un problema medido.
- **E9.** Lo que pertenece a una Beta posterior no se implementa: si surge, va como idea a `docs/ideas/unrefined/` (sdlc/ideas.md) y se menciona en una línea.

### 6.3 Herramientas de Claude Code

- **E10.** El revisor de F27 es el agente `code-reviewer`; si el diff toca `auth/`, `common/Security*` o la configuración, lanza también `security-reviewer`. El agente `project-state-reviewer` hace la comprobación de F1 y de los pasos 5 y 6 del onboarding.
