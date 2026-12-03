# Estrategia de desarrollo por fases (desde Beta 4)

Cada Beta se construye en tres fases consecutivas. Una Beta no se cierra hasta completar las tres,
y no se salta ni se fusiona una fase salvo petición explícita del desarrollador.

## Fase 1 — Esqueleto en Java puro
Objetivo: modelar responsabilidades y contratos sin que el framework haga nada por detrás.
- Permitido: paquetes (layout por feature existente), clases, interfaces, records, enums, campos,
  constructores, firmas, cuerpos simples (`if`, `for`, `while`, `switch`), excepciones propias,
  inyección manual por constructor (`new SpotService(spotRepository)`), colecciones simples.
- Prohibido en código NUEVO: anotaciones Spring (`@Service`, `@RestController`, `@Transactional`,
  `@Valid`…), anotaciones JPA (`@Entity`, `@Column`…), Lombok, MapStruct, lambdas, streams,
  method references, optimizaciones.
- El código de Betas anteriores que ya usa Spring NO se reescribe; las clases nuevas pueden usarlo.
- Tests: compila + unit tests JUnit puros (sin contexto Spring) para la lógica de negocio
  (ownership, validaciones). No se espera que funcione por HTTP.
- Sección "Concepto nuevo" centrada en Java/OOP. Si algo cambiará en Fase 2, una línea y seguir.
- Salida: revisión 🔴🟠🟡🟢 hecha y commit `feat(<feature>): add plain Java skeleton for ...`.

## Fase 2 — Integración con Spring
- Estereotipos y DI, mapeos JPA + migración Flyway, Bean Validation, reglas de Spring Security,
  `@Transactional`, manejo de errores (`@RestControllerAdvice`, vía ADR), Lombok/MapStruct solo si
  eliminan boilerplate real y repetido.
- Por cada anotación: explicar QUÉ hace ahora el framework que en Fase 1 se hacía a mano (o no se hacía).
- Si el framework obliga a cambiar el esqueleto (constructor protegido para JPA, campo mutable…),
  hacerlo explícito y explicar por qué.
- Tests: integración (Testcontainers), `@WebMvcTest` de los endpoints nuevos; los de Fase 1 siguen en verde.

## Fase 3 — Refinamiento
- Lambdas, streams, `Optional`, estructuras de datos más adecuadas, eliminar duplicación, naming.
- No cambia comportamiento: los tests pasan antes y después. Cada refactor indica antes/después y por qué.
- Optimización solo con un problema real identificado. Commits `refactor(...)`. Al final, Beta cerrada.

## Si una fase posterior revela un fallo de diseño
Parar, explicar el fallo y corregir el diseño deliberadamente; no parchear alrededor.
