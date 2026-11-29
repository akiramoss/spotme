# SpotMe

App de bookmarks geolocalizados personales: el usuario guarda lugares (cafeterías, spots para
fotos, sitios para estudiar) con descripción, categoría, visibilidad y ubicación en su propio
mapa. Estado: Beta 1 en desarrollo, sin funcionalidad social. Hoy existen auth (registro/login con
JWT), el modelo de `Spot` y su repositorio; aún no hay API REST de spots.

## Stack
- Java 25, Spring Boot 4.1.1, Maven (wrapper `./mvnw`)
- Spring Web MVC, Spring Data JPA, Spring Security, Bean Validation
- PostgreSQL + Flyway (`ddl-auto=validate`, `open-in-view=false`)
- JWT con jjwt 0.13
- Tests: JUnit 5, Mockito, AssertJ, Testcontainers (PostgreSQL) en los tests de repositorio

## Estructura (paquete `com.spotme`, organizado por funcionalidad)
- `auth/` -> `controller/AuthController`, `dto/` (records `RegisterRequest`, `LoginRequest`,
  `AuthResponse`), `exception/`, `security/` (`JwtService`, `JwtAuthenticationFilter`), `service/AuthService`
- `spot/` -> `domain/` (`Spot`, `Category`, `Visibility`), `repository/SpotRepository`
- `user/` -> `domain/User`, `repository/UserRepository`
- `common/` -> `AuditableEntity` (created/updated vía JPA auditing), `JpaAuditingConfig`,
  `SecurityBeansConfig`, `SecurityFilterChainConfig`, `HealthController`
- `src/main/resources/db/migration/` -> migraciones Flyway `V1__...`, `V2__...`, `V3__...`

## API
- `GET  /api/v1/health` -> público
- `POST /auth/register` -> 201 + `AuthResponse`; 409 si el usuario ya existe
- `POST /auth/login` -> 200 + `AuthResponse`; 401 si las credenciales son inválidas
- Todo lo demás requiere `Authorization: Bearer <JWT>` (`anyRequest().authenticated()`).

## Comandos
- Compilar y tests: `./mvnw clean verify`   (Windows: `.\mvnw clean verify`)
- Solo tests:       `./mvnw test`  ·  un test: `./mvnw test -Dtest=AuthServiceTest`
- Arrancar:         `./mvnw spring-boot:run` (http://localhost:8080)
- Los tests de repositorio usan Testcontainers: necesitan Docker en marcha.

## Entorno
- PostgreSQL local: `jdbc:postgresql://localhost:5432/spotme`, usuario `spotme_user`.
- Variables obligatorias: `DB_PASSWORD`, `JWT_SECRET`. Nunca poner valores reales en el repo.

## Convenciones
- Código, nombres y Javadoc en inglés; README y documentación del proyecto en español.
- Inyección por constructor. DTOs como `record` con Bean Validation; nunca devolver entidades JPA.
- Esquema solo vía Flyway: nueva migración `V<N+1>__<descripcion>.sql`; nunca editar una migración ya aplicada.
- Entidades nuevas extienden `AuditableEntity`.
- Rutas nuevas de la API bajo `/api/v1/...`.
- Errores: hoy cada controlador tiene sus `@ExceptionHandler` y devuelve texto plano. Al añadir la
  API de spots, proponer (ADR) un `@RestControllerAdvice` global con un cuerpo de error JSON común.

## Flujo de trabajo
- Funcionalidad nueva -> skill `feature-planning` (spec en `docs/specs/`, diseño y diagramas en
  `docs/architecture/`, decisiones en `docs/adr/`) antes de escribir código.
- Una rama por cambio (`feature/`, `refactor/`, `critical/`, `docs/`) desde `main`; Conventional Commits.
- Antes de decir "hecho": `./mvnw clean verify` en verde. Revisión con `code-reviewer`; cambios en
  auth/JWT/seguridad también con `security-reviewer`.
