# Spec — Beta <N>: <Feature>

- Estado: borrador | aprobada | implementada
- Fecha:
- ADRs relacionados:

## 1. Objetivo
Una o dos frases: qué problema real de SpotMe resuelve AHORA.

## 2. Alcance
**Incluye:**
**No incluye (y en qué Beta llegaría):**

## 3. Casos de uso
| ID | Actor | Caso de uso | Resultado | Errores |
|---|---|---|---|---|
| UC-1 | Usuario autenticado | | | |

## 4. Reglas de negocio
- RN-1:

## 5. Modelo
Clases / records / enums nuevos o modificados y su responsabilidad. Diagrama Mermaid si ayuda.

## 6. Contrato API
| Método | Ruta | Request | Response | Códigos |
|---|---|---|---|---|

## 7. Persistencia
Migraciones Flyway nuevas (`V<N>__...`) y su contenido a alto nivel.

## 8. Seguridad
Autenticación, ownership, validación de entrada.

## 9. Plan por fases
### Fase 1 — Esqueleto Java puro
- Clases y firmas:
- Unit tests:
- Piezas que escribe el desarrollador (TODO(human)):
- Commit: `feat(<scope>): add plain Java skeleton for ...`
### Fase 2 — Integración Spring
- Anotaciones / migraciones / config:
- Tests de integración y de controller:
- Commit(s):
### Fase 3 — Refinamiento
- Candidatos (con justificación):
- Commit(s): `refactor(<scope>): ...`

## 10. Criterios de aceptación
- [ ] `./mvnw clean verify` en verde
- [ ] Revisión `code-reviewer` sin 🔴 (y `security-reviewer` si aplica)
