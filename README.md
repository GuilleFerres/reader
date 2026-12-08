# Reader

Aplicación para registrar tus lecturas: libros que **quieres leer**, que **estás leyendo** y que **has leído**.
Web en React; móvil con Expo (ver `docs/architecture/adr-0001-mobile-strategy.md`).

## Cómo se trabaja en este repo

Desarrollo asistido por agentes con roles separados (detalle en `AGENTS.md` y `docs/architecture/agents.md`):

- **Claude Code** — orquestador: specs, ramas, delegación, PRs.
- **Cursor** — ejecutor: implementa código y tests.
- **Codex** — revisor: aprueba o rechaza antes de subir al repositorio.

Ramas: `REA-<n>/<tipo>/<slug>` · Commits: `<tipo>(<ámbito>): <resumen> [REA-<n>]`

## Puesta en marcha

```bash
git config core.hooksPath .githooks   # activa los quality gates
nvm use                               # Node 20
```
