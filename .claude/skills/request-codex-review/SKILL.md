---
name: request-codex-review
description: Pide a Codex que revise el diff de una tarea REA-<n> contra main y registre el veredicto en docs/reviews/REA-<n>.md. Úsala después de que Cursor termine y los checks locales pasen, y antes de cualquier push.
---

# request-codex-review

Codex es el **revisor**: el quality gate antes de subir al repositorio. Su checklist está en
`.agents/skills/review-gate/SKILL.md`.

## Invocación

```bash
mkdir -p .tmp && SHA=$(git rev-parse HEAD)
codex exec --sandbox read-only -o .tmp/codex-review-REA-<n>.md \
  "Eres el REVISOR de este repo. Sigue .agents/skills/review-gate/SKILL.md. \
Revisa los cambios de la rama actual contra main (git diff main...HEAD) para la tarea REA-<n>, \
cuya spec es docs/tasks/REA-<n>.md. Commit revisado: $SHA. \
Devuelve SOLO el contenido markdown del informe siguiendo docs/reviews/_TEMPLATE.md."
```

Codex corre en `read-only`: no puede modificar el repo. Tú guardas su informe tal cual.

## Registrar el veredicto

1. Si `docs/reviews/REA-<n>.md` ya existe, añade la nueva iteración al final (no borres las anteriores);
   si no, crea el archivo con el contenido de `.tmp/codex-review-REA-<n>.md`.
2. Comprueba que contiene las líneas `Veredicto: APPROVED|CHANGES_REQUESTED` y `Commit revisado: <SHA>`
   y que el SHA coincide con `HEAD`. El hook `pre-push` usa **la última** aparición de ambas.
3. Commit (solo este archivo):
   ```bash
   git add docs/reviews/REA-<n>.md
   git commit -m "docs(agents): codex review iteration <k> [REA-<n>]"
   ```

## Decidir

- `APPROVED` → `publish-task`.
- `CHANGES_REQUESTED` → `delegate-to-cursor` (modo corrección). Máximo 3 iteraciones; después pregunta al usuario.
- Si discrepas de un hallazgo, no lo ignores en silencio: explícaselo al usuario y que decida.
