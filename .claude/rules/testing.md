---
paths:
  - "src/test/**"
---

# Testing

Ciclo: entender → definir comportamiento esperado → cambiar → ejecutar tests → inspeccionar → revisar diff → commit.

Tipos de test y cuándo usarlos:
- **Unit (JUnit 6 + Mockito + AssertJ)**, sin contexto Spring: lógica de dominio y servicios
  (ej. `AuthServiceTest`, `JwtServiceTest`, `SpotTest`). Es lo único disponible en Fase 1.
- **Slice de repositorio**: `@DataJpaTest` + `@AutoConfigureTestDatabase(replace = NONE)` +
  `@Testcontainers` + `@ServiceConnection` con `postgres:17` + `@Import(JpaAuditingConfig.class)`
  (ver `SpotRepositoryTest`). Requiere Docker.
- **Controller**: `@WebMvcTest(XController.class)` + `MockMvc` + `@MockitoBean` (no `@MockBean`,
  eliminado en Boot 4). `ObjectMapper` es Jackson 3: `tools.jackson.databind.ObjectMapper`.

Convenciones:
- Nombre de método descriptivo del comportamiento (`savesAndFindsSpotWithOwner`).
- Arrange / Act / Assert visibles; una razón de fallo por test.
- Cubrir caminos de error (409, 401, 403/404 de ownership, validación 400), no solo el feliz.
- Un test no se "arregla" relajando la aserción: si falla, entender por qué.
