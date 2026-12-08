---
name: publish-task
description: Sube la rama de una tarea REA-<n> aprobada por Codex y abre la Pull Request contra main en GitHub. Úsala solo cuando docs/reviews/REA-<n>.md tenga Veredicto APPROVED sobre el último commit de código.
---

# publish-task

## Comprobaciones previas

```bash
git config core.hooksPath          # debe ser .githooks
git status --porcelain             # vacío
grep -E '^Veredicto:' docs/reviews/REA-<n>.md | tail -1   # APPROVED
```

El hook `.githooks/pre-push` bloquea el push si la rama no cumple la nomenclatura, si el último veredicto
no es `APPROVED` o si hay cambios de código posteriores al commit revisado. **Nunca uses `--no-verify`.**

## Publicar

La primera vez en la sesión, confirma con el usuario antes de hacer push.

```bash
git push -u origin HEAD
gh pr create --base main --head "$(git branch --show-current)" \
  --title "<tipo>(<ámbito>): <resumen> [REA-<n>]" \
  --body-file .tmp/pr-REA-<n>.md
```

Cuerpo de la PR (`.tmp/pr-REA-<n>.md`):

```markdown
## REA-<n> — <título>

**Spec:** docs/tasks/REA-<n>.md
**Review Codex:** docs/reviews/REA-<n>.md — APPROVED (iteración <k>)

### Cambios
- ...

### Cómo probarlo
- ...
```

Termina el cuerpo con la línea de atribución que indique el sistema.

## Después

- Informa al usuario: rama, URL de la PR, resumen y veredicto.
- No hagas merge: lo hace el usuario.
