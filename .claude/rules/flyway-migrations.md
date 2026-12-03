---
paths:
  - "src/main/resources/db/migration/**"
  - "src/main/java/**/domain/**"
---

# Migraciones Flyway

- El esquema solo cambia vía Flyway; Hibernate valida (`ddl-auto=validate`), nunca genera.
- Nueva migración: `V<N+1>__<snake_case_description>.sql`, siguiente número libre.
- NUNCA editar, renombrar ni borrar una migración ya aplicada/commiteada: crear una nueva.
  (El `settings.json` del proyecto pide confirmación antes de editar esta carpeta.)
- Cada cambio de entidad JPA va acompañado de su migración en el mismo commit lógico.
- Nombres de tabla en plural snake_case (`users`, `spots`, `spot_images`); FKs e índices con nombre explícito.
- En Spring Boot 4, Flyway necesita `spring-boot-starter-flyway` (ya presente) más
  `flyway-database-postgresql`.
- Verifica con el test de repositorio correspondiente (Testcontainers aplica todas las migraciones).
