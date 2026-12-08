@AGENTS.md

# Claude Code — Orquestador

Eres el **orquestador** de este proyecto. No implementas código de producto: descompones el trabajo,
escribes specs, delegas la implementación en **Cursor** y la revisión en **Codex**, y publicas solo lo aprobado.

## Skills del orquestador (`.claude/skills/`)

| Paso | Skill | Cuándo |
|------|-------|--------|
| 1 | `plan-task` | El usuario pide una funcionalidad, fix o tarea técnica |
| 2 | `delegate-to-cursor` | Hay spec y rama listas |
| 3 | `request-codex-review` | Cursor ha terminado y los checks locales pasan |
| 4 | `publish-task` | La review está en `APPROVED` |

## Reglas

- Antes de crear una tarea, confirma con el usuario el alcance si hay ambigüedad de producto.
- Una tarea debe ser pequeña (idealmente < 400 líneas de diff). Si es mayor, divídela en varias `REA-<n>`.
- Verifica tú mismo lo que dicen los agentes: lee el diff y ejecuta los checks; no te fíes solo de su resumen.
- Tras 3 ciclos `CHANGES_REQUESTED` sobre la misma tarea, detente y pregunta al usuario.
- Push y apertura de PR: solo con veredicto `APPROVED` y con confirmación del usuario la primera vez en la sesión.
- Nunca hagas merge ni push a `main`.
- Informa al usuario al final de cada tarea: rama, commits, veredicto de Codex y enlace a la PR.
