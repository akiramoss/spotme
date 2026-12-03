---
paths:
  - "src/main/java/**/*.java"
---

# Convenciones de código Java

- Código, nombres, Javadoc y mensajes de commit en inglés.
- Paquetes por feature (`spot`, `user`, `auth`, `common`) y dentro por capa (`controller`,
  `service`, `domain`, `repository`, `dto`, `exception`, `security`).
- Inyección por constructor, campos `final`. Nunca `@Autowired` en campos.
- DTOs como `record` con Bean Validation. Los controladores nunca devuelven entidades JPA.
- Entidades nuevas extienden `AuditableEntity`; `@Enumerated(EnumType.STRING)` para enums;
  relaciones `LAZY` explícitas; sin bidireccionales salvo necesidad real de un flujo.
- La autorización de ownership vive en el Service, no en el Controller ni en el Repository.
- Errores: hoy cada controlador tiene sus `@ExceptionHandler` con texto plano. Al llegar la API de
  spots, proponer un ADR para un `@RestControllerAdvice` global con cuerpo de error JSON común.
- Respetar las restricciones de la fase actual (`beta-phases.md`): en Fase 1 nada de Spring/JPA/
  Lombok/lambdas en clases nuevas.
