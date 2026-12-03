---
name: commit
description: Cierra una unidad de trabajo de SpotMe siguiendo el Change & Test y el Git Commit Protocol — verifica, revisa, propone el mensaje y commitea tras confirmación.
argument-hint: "[descripción opcional del cambio]"
disable-model-invocation: true
allowed-tools: Bash(git status *), Bash(git diff *), Bash(git branch *), Bash(git log *)
---

# Commit protocol

## Estado actual
- Rama: !`git branch --show-current`
- Cambios: !`git status --short || true`
- Resumen del diff: !`git diff HEAD --stat || true`

Descripción del desarrollador: $ARGUMENTS

## Pasos (para en cuanto uno falle)
1. **Rama**: si estás en `main`, para y propone crear `feature/…`, `refactor/…`, `critical/…`
   o `docs/…`. No commitees en `main`.
2. **Un cambio lógico**: si el diff mezcla cosas sin relación (p. ej. una feature y un refactor),
   propone separarlas en varios commits y qué archivos van en cada uno.
3. **Verificar**: `./mvnw -q -B clean verify` (Windows: `.\mvnw.cmd`). Si falla, muestra el
   error y para. No se commitea trabajo roto salvo petición explícita.
4. **Revisar**: lanza `code-reviewer`; si el diff toca `auth/`, `common/Security*`,
   `application*.properties` o endpoints protegidos, también `security-reviewer`.
   Cualquier 🔴 bloquea el commit: muéstralo y para.
5. **Alcance**: confirma que nada pertenece a otra Beta o fase.
6. **Mensaje**: propón un Conventional Commit en inglés:
   `type(scope): imperative summary` (≤ 72 caracteres, minúsculas, sin punto final).
   - types: `feat`, `fix`, `refactor`, `test`, `docs`, `build`, `chore`
   - scopes: `spot`, `user`, `auth`, `common`, `db`, `claude`, `docs`
   - cuerpo opcional: el porqué, no el qué.
7. **Confirmación**: muestra archivos + mensaje y ESPERA el "ok" del desarrollador.
8. `git add` de los archivos concretos (nunca `git add -A` a ciegas; nunca `.env` ni secretos)
   y `git commit`. No hagas `push` salvo que lo pida.
