# Arquitectura de agentes

## Roles

| Agente | Herramienta | Rol | Configuración |
|--------|-------------|-----|---------------|
| Orquestador | Claude Code | Planifica, escribe specs, delega, verifica y publica | `CLAUDE.md`, `.claude/skills/` |
| Ejecutor | Cursor (`cursor-agent`) | Implementa código + tests de una spec | `.cursor/rules/*.mdc`, `AGENTS.md` |
| Revisor | Codex (`codex exec`) | Quality gate antes del push | `.agents/skills/review-gate/`, `AGENTS.md` |

`AGENTS.md` es la fuente única de verdad común a los tres (Codex y Cursor lo leen de forma nativa;
Claude lo importa desde `CLAUDE.md` con `@AGENTS.md`).

## Flujo

```
 Usuario
   │ petición
   ▼
 Claude ── plan-task ──► docs/tasks/REA-n.md + rama REA-n/<tipo>/<slug>
   │
   │ delegate-to-cursor  (cursor-agent -p --force)
   ▼
 Cursor ──► commits de código + tests en la rama
   │
   │ Claude verifica: diff, formato de commits, lint/typecheck/test
   │ request-codex-review (codex exec --sandbox read-only)
   ▼
 Codex ──► informe ──► Claude lo guarda en docs/reviews/REA-n.md
   │
   ├── CHANGES_REQUESTED ──► vuelta a Cursor (máx. 3 iteraciones)
   │
   └── APPROVED
         │ publish-task: git push (pre-push valida) + gh pr create
         ▼
       Usuario revisa la PR y hace merge
```

## Contratos entre agentes

- **Spec** (`docs/tasks/REA-n.md`): Claude → Cursor. Alcance, archivos permitidos, criterios de aceptación verificables.
- **Review** (`docs/reviews/REA-n.md`): Codex → Claude/Cursor. Veredicto + commit revisado + hallazgos con archivo:línea.
- Todo queda versionado en Git: trazabilidad completa de qué se pidió, qué se hizo y quién lo aprobó.

## Garantías automáticas (`.githooks/`)

| Hook | Garantiza |
|------|-----------|
| `commit-msg` | `<tipo>(<ámbito>): <resumen> [REA-n]` |
| `pre-push` | Rama `REA-n/<tipo>/<slug>`; sin push directo a `main`; último veredicto de Codex `APPROVED`; ningún cambio de código después del commit revisado |

Activar en cada clon: `git config core.hooksPath .githooks`.

Recomendado además en GitHub: protección de `main` (PR obligatoria, sin push directo).

## Separación de permisos

- Cursor no puede editar `docs/reviews/` ni la configuración de agentes → no puede autoaprobarse.
- Codex corre en `--sandbox read-only` → no puede cambiar el código que revisa.
- Claude no escribe código de producto → el ejecutor y el revisor son siempre agentes distintos.
