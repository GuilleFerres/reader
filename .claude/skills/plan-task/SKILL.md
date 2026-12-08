---
name: plan-task
description: Convierte una petición del usuario en una tarea REA-<n> con spec en docs/tasks/ y su rama Git. Úsala al empezar cualquier funcionalidad, fix o tarea técnica de Reader, antes de delegar en Cursor.
---

# plan-task

## Pasos

1. **Número de tarea.** Si el usuario da un código `REA-<n>`, úsalo. Si no, toma el mayor `n` de
   `docs/tasks/REA-*.md` y suma 1:
   ```bash
   ls docs/tasks | grep -oE '^REA-[0-9]+' | sed 's/REA-//' | sort -n | tail -1
   ```
2. **Tipo** (`feat|fix|chore|docs|refactor|test|perf|ci|build|style`) y **slug** kebab-case corto (2–5 palabras, inglés).
3. **Alcance.** Si la petición es ambigua en lo funcional, pregunta al usuario antes de seguir.
   Si el diff estimado supera ~400 líneas, divide en varias tareas.
4. **Rama** desde `main` actualizado:
   ```bash
   git switch main && git pull --ff-only origin main   # omitir el pull si el remoto aún está vacío
   git switch -c REA-<n>/<tipo>/<slug>
   ```
5. **Spec.** Copia `docs/tasks/_TEMPLATE.md` a `docs/tasks/REA-<n>.md` y rellénala. Los criterios de
   aceptación deben ser verificables (un test o una comprobación concreta por criterio). Indica
   explícitamente qué archivos/paquetes se pueden tocar y cuáles no.
6. **Commit** de la spec:
   ```bash
   git add docs/tasks/REA-<n>.md
   git commit -m "docs(agents): add spec for <slug> [REA-<n>]"
   ```
7. Resume al usuario la spec en 3–5 líneas y continúa con `delegate-to-cursor`.
