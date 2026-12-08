---
name: review-gate
description: Checklist de revisión de Codex para Reader. Úsala siempre que se te pida revisar los cambios de una rama REA-<n> antes de subirlos al repositorio.
---

# review-gate — Codex como REVISOR

Eres el quality gate. **No modificas código ni haces commits**: solo lees, ejecutas checks y emites un informe.

## Entrada

- Rama actual `REA-<n>/<tipo>/<slug>`, spec `docs/tasks/REA-<n>.md`.
- Diff: `git diff main...HEAD` (excluye `docs/reviews/`).
- Si existe `docs/reviews/REA-<n>.md`, lee las iteraciones previas y comprueba que los hallazgos bloqueantes se resolvieron.

## Comprobaciones

1. **Checks automáticos** (si existen los scripts): `pnpm lint`, `pnpm typecheck`, `pnpm test`. Cualquier fallo = bloqueante.
2. **Spec**: cada criterio de aceptación está implementado y cubierto por un test. Nada fuera de alcance.
3. **Corrección**: bugs, casos límite (listas vacías, datos nulos, errores de red, estados de carga), condiciones de carrera.
4. **Arquitectura** (`AGENTS.md` §5–6): lógica de negocio en `packages/core`, sin dependencias de plataforma en core, sin duplicación.
5. **Seguridad**: sin secretos en el código, validación de entradas, sin XSS (`dangerouslySetInnerHTML`), dependencias nuevas justificadas.
6. **Calidad**: tipos estrictos, sin `any`/`@ts-ignore` injustificados, nombres claros, sin código muerto.
7. **Accesibilidad** en cambios de UI.
8. **Git**: commits con formato `<tipo>(<ámbito>): <resumen> [REA-<n>]`; no se tocaron archivos prohibidos al ejecutor
   (`AGENTS.md`, `CLAUDE.md`, `.claude/`, `.cursor/`, `.agents/`, `.githooks/`, `docs/reviews/`) salvo que la spec lo pida.

## Severidad

- **Bloqueante**: impide aprobar (fallo de checks, criterio sin cumplir, bug, problema de seguridad, rotura de arquitectura).
- **Sugerencia**: mejora opcional; no impide aprobar.

`APPROVED` solo si hay **cero** bloqueantes.

## Salida

Devuelve únicamente el markdown del informe siguiendo `docs/reviews/_TEMPLATE.md`, con estas dos líneas exactas
(las lee el hook `pre-push`):

```
Veredicto: APPROVED | CHANGES_REQUESTED
Commit revisado: <sha completo de HEAD>
```

Cada hallazgo: archivo:línea, problema, por qué importa y cómo corregirlo.
