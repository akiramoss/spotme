---
paths:
  - "src/main/java/com/spotme/auth/**"
  - "src/main/java/com/spotme/common/Security*.java"
  - "src/main/resources/application*.properties"
---

# Seguridad (auth / JWT / Spring Security)

- Diseño cerrado de Beta 3: JWT stateless único (sin refresh token), 7 días, claims `sub`=userId y
  `username`; BCrypt vía `PasswordEncoder`; `/auth/**` y `/api/v1/health` públicos, el resto autenticado.
- `JWT_SECRET` y `DB_PASSWORD` solo por variable de entorno. Nunca un secreto real en código,
  properties, tests ni logs. En tests, secretos de prueba claramente falsos.
- Login: mismo error (401) para usuario inexistente y contraseña incorrecta (no filtrar qué falló).
- No loguear contraseñas, tokens ni cabeceras `Authorization`.
- Ownership de recursos: comprobar en el Service con el id del usuario autenticado (del token),
  nunca con un id que venga en el body o la URL.
- Cualquier cambio aquí se revisa también con el agente `security-reviewer`.
