---
name: delegate-to-cursor
description: Delega la implementación de una spec docs/tasks/REA-<n>.md en Cursor (cursor-agent en modo headless) y verifica el resultado. Úsala cuando la spec y la rama de una tarea de Reader estén listas o cuando Codex haya pedido cambios.
---

# delegate-to-cursor

Cursor es el **ejecutor**. Sus reglas viven en `.cursor/rules/` y en `AGENTS.md`.

## Precondiciones

- Estás en la rama `REA-<n>/<tipo>/<slug>` y el árbol de trabajo está limpio (`git status --porcelain` vacío).
- Existe `docs/tasks/REA-<n>.md` commiteada.

## Invocación

Primera implementación:

```bash
cursor-agent -p --force --trust --output-format text \
  "Eres el EJECUTOR de este repo. Lee AGENTS.md y .cursor/rules/. \
Implementa exactamente la spec docs/tasks/REA-<n>.md en la rama actual. \
No crees ramas, no hagas push, no edites docs/reviews/. \
Ejecuta pnpm lint, pnpm typecheck y pnpm test hasta que pasen. \
Haz commits con el formato '<tipo>(<ámbito>): <resumen> [REA-<n>]'. \
Al terminar, añade a la sección 'Notas de implementación' de la spec lo que hiciste, decisiones y dudas, y commitea."
```

Corrección tras una review con `CHANGES_REQUESTED`:

```bash
cursor-agent -p --force --trust --output-format text \
  "Eres el EJECUTOR. Lee docs/reviews/REA-<n>.md (iteración <k>) y corrige TODOS los hallazgos \
bloqueantes sin ampliar el alcance de docs/tasks/REA-<n>.md. Vuelve a pasar lint, typecheck y tests \
y commitea con '[REA-<n>]'."
```

Para tareas largas, lanza el comando con `run_in_background` y espera la notificación; no hagas polling.

## Verificación (obligatoria, la haces tú)

1. `git log --oneline main..HEAD` — commits con formato correcto.
2. `git diff --stat main...HEAD` — solo toca archivos permitidos por la spec.
3. `pnpm lint && pnpm typecheck && pnpm test` — en verde.
4. Si algo falla, re-delega en Cursor con el error concreto (no lo arregles tú).

Cuando todo pase, continúa con `request-codex-review`.
