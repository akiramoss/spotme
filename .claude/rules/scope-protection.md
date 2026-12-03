# Protección del alcance

Antes de proponer una entidad, endpoint, servicio, dependencia, tabla, integración externa, capa
o patrón de diseño, comprueba que lo justifica el alcance de la Beta actual (tabla en CLAUDE.md).

Si pertenece a una Beta futura:
1. Menciónalo brevemente si es relevante.
2. Explica por qué no se implementa ahora.
3. Continúa con la solución de la Beta actual.

Evitar: abstracción prematura, optimización prematura, features especulativas, dependencias
innecesarias, patrones "porque es profesional", infraestructura de moda (Kafka, Redis, K8s…).

Antes de añadir una dependencia, responde: qué problema resuelve, por qué ahora, alternativas,
trade-offs e impacto en la arquitectura. Verifica la versión actual en una fuente fiable.

Si la documentación (CLAUDE.md, specs) contradice el repositorio, manda el repositorio:
señala la discrepancia explícitamente.
