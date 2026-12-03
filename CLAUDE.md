# SpotMe

App de bookmarks geolocalizados personales: el usuario guarda lugares ("spots": cafeterías, sitios
para fotos, para estudiar) con descripción, categoría, visibilidad, imágenes y ubicación en su propio
mapa. Es también un proyecto de aprendizaje de Ingeniería del Software: el objetivo es que el
desarrollador entienda cada decisión, no producir la mayor cantidad de código.

## Estado y roadmap
El repositorio es la fuente de verdad: verifica el estado con `/session-start` antes de asumir nada.

| Beta | Alcance | Estado |
|---|---|---|
| 1 | Bookmark personal de spots | cerrada |
| 2 | Modelo de dominio: `User`, `Spot`, imágenes, Flyway | cerrada |
| 3 | Registro/login con Spring Security + JWT | implementada |
| 4 | CRUD de `Spot` con ownership y DTOs | **siguiente** |
| 5 | Followers | futura |
| 6 | Ver/compartir spots de otros (activa `visibility`) | futura |
| 7+ | Rutas, meetings, likes/comentarios, notificaciones | futura |

Desde Beta 4, cada Beta se construye en 3 fases (ver `.claude/rules/beta-phases.md`):
**Fase 1** esqueleto Java puro → **Fase 2** integración Spring → **Fase 3** refinamiento.
No implementar nada de una Beta o fase posterior; mencionarlo en una línea si es relevante.

## Stack
- Java 25, Spring Boot 4.1.1 (Spring Framework 7), Maven (wrapper `./mvnw`)
- Spring Web MVC, Spring Data JPA/Hibernate, Spring Security, Bean Validation, Jackson 3 (`tools.jackson`)
- PostgreSQL 17 + Flyway (`ddl-auto=validate`, `open-in-view=false`)
- JWT con jjwt 0.13 (stateless, sin refresh token, 7 días, claims `sub`=id + `username`)
- Tests: JUnit 6 (Jupiter), Mockito (`@MockitoBean`), AssertJ, Testcontainers (`postgres:17`)

## Estructura (paquete `com.spotme`, layered architecture por feature)
`controller → service → domain → repository`. Sin Clean/Hexagonal/DDD ni microservicios por ahora.
- `auth/` → `controller/AuthController`, `dto/` (records), `exception/`, `security/` (`JwtService`,
  `JwtAuthenticationFilter`), `service/AuthService`
- `spot/` → `domain/` (`Spot`, `Category` enum, `Visibility` enum), `repository/SpotRepository`
- `user/` → `domain/User`, `repository/UserRepository`
- `common/` → `AuditableEntity`, `JpaAuditingConfig`, `SecurityBeansConfig`,
  `SecurityFilterChainConfig`, `HealthController`
- `src/main/resources/db/migration/` → `V1__`, `V2__`, `V3__`
- `docs/specs/`, `docs/architecture/`, `docs/adr/` → specs, diseño y ADRs por feature

## Decisiones de dominio vigentes (no reabrir sin motivo)
- IDs `Long` IDENTITY. Timestamps con auditoría de Spring Data (`AuditableEntity`).
- `Spot` → `User`: `@ManyToOne(fetch = LAZY)` unidireccional; `User` no conoce sus spots.
- `Category`: enum de 10 valores. Imágenes: `@ElementCollection` + `@OrderColumn`, máx. 5, opcionales.
- `visibility` existe pero es siempre `PRIVATE` hasta Beta 6.
- Ownership: se comprueba en el Service (`spot.getUser().getId()` vs usuario autenticado).

## API actual
- `GET  /api/v1/health` → público
- `POST /auth/register` → 201 + `AuthResponse`; 409 si ya existe
- `POST /auth/login` → 200 + `AuthResponse`; 401 si credenciales inválidas
- Todo lo demás requiere `Authorization: Bearer <JWT>`. Rutas nuevas bajo `/api/v1/...`.

## Comandos
- Build + tests: `./mvnw clean verify` (Windows: `.\mvnw.cmd clean verify`)
- Un test: `./mvnw test -Dtest=AuthServiceTest`
- Arrancar: `./mvnw spring-boot:run` → http://localhost:8080
- Postgres local: contenedor Docker `spotme-postgres` (puerto 5432). Testcontainers necesita Docker.
- Variables obligatorias: `DB_PASSWORD`, `JWT_SECRET`. Nunca escribir valores reales en el repo.

## Cómo trabajar en este repo
- Antes de codificar: `/session-start` (estado real) y, para algo nuevo, `/feature-planning`.
- El desarrollador escribe el código importante. Pregunta antes de dar la solución completa;
  formato de respuesta en el output style `spotme-mentor` (activo por defecto en `.claude/settings.json`).
- Una rama por cambio desde `main` (`feature/`, `refactor/`, `critical/`, `docs/`); Conventional Commits
  en inglés, un cambio lógico por commit. Usa `/commit`.
- Antes de decir "hecho": `./mvnw clean verify` en verde, revisión con el agente `code-reviewer`
  y, si toca auth/JWT/seguridad, también `security-reviewer`.
- Versiones de librerías: verifícalas en una fuente fiable antes de recomendarlas.
- Regla de oro: "¿Esto resuelve un problema real que SpotMe tiene AHORA?"
