# AGENTS.md — Reader

Fuente única de verdad para **todos** los agentes que trabajan en este repo (Claude Code, Cursor y Codex).
Si una instrucción de una herramienta concreta contradice este archivo, manda este archivo.

## 1. Producto

**Reader** es una aplicación para llevar el registro de lectura personal. El usuario puede anotar libros en tres estados:

| Estado      | Clave        | Significado                 |
|-------------|--------------|-----------------------------|
| Quiero leer | `want_to_read` | Pendiente, en la lista de deseos |
| Leyendo     | `reading`      | En curso (con progreso opcional) |
| Leído       | `read`         | Terminado (fecha, valoración, notas) |

Plataformas: **web (React)** primero, **móvil** después reutilizando la lógica compartida.
Ver `docs/architecture/adr-0001-mobile-strategy.md`.

## 2. Roles de los agentes

| Agente | Rol | Puede | No puede |
|--------|-----|-------|----------|
| **Claude Code** | Orquestador | Analizar, planificar, escribir specs de tarea (`docs/tasks/`), crear ramas, invocar a Cursor y a Codex, hacer push y abrir PR **tras aprobación de Codex** | Escribir código de producto (`apps/`, `packages/`) salvo correcciones triviales pedidas explícitamente por el usuario |
| **Cursor** | Ejecutor | Implementar el código y los tests de **una** spec, hacer commits en la rama de la tarea | Cambiar el alcance de la spec, crear ramas, hacer push, fusionar, editar `docs/reviews/` |
| **Codex** | Revisor (quality gate) | Leer el diff, ejecutar lint/tests en solo lectura, escribir el veredicto en `docs/reviews/` | Modificar código, hacer commits de código, push o merge |

Nadie hace merge a `main`: el merge de la PR lo hace **el usuario** en GitHub.

## 3. Flujo de trabajo

```
Usuario ──► Claude (orquestador)
              │ 1. plan-task: spec docs/tasks/REA-<n>.md + rama REA-<n>/<tipo>/<slug>
              ▼
            Cursor (ejecutor)
              │ 2. implementa + tests + commits en la rama
              ▼
            Codex (revisor)
              │ 3. revisa diff vs main → docs/reviews/REA-<n>.md
              │    CHANGES_REQUESTED ──► vuelve a 2 (máx. 3 iteraciones, luego decide el usuario)
              ▼ APPROVED
            Claude
              │ 4. push + PR a main (el hook pre-push verifica el veredicto)
              ▼
            Usuario revisa y hace merge
```

Artefactos de traspaso (son el contrato entre agentes, siempre en el repo):

- `docs/tasks/REA-<n>.md` — spec escrita por Claude. Plantilla: `docs/tasks/_TEMPLATE.md`.
- `docs/reviews/REA-<n>.md` — veredicto escrito por Codex. Plantilla: `docs/reviews/_TEMPLATE.md`.

## 4. Convenciones Git

### Ramas

```
REA-<número>/<tipo>/<descripcion-en-kebab-case>
```

- Tipos permitidos: `feat`, `fix`, `chore`, `docs`, `refactor`, `test`, `perf`, `ci`, `build`, `style`.
- Ejemplos: `REA-1/chore/monorepo-setup`, `REA-12/feat/book-search`, `REA-27/fix/progress-overflow`.
- Una rama = una tarea = una spec. Siempre parte de `main` actualizado.
- Regex validada por `.githooks/pre-push`:
  `^REA-[0-9]+/(feat|fix|chore|docs|refactor|test|perf|ci|build|style)/[a-z0-9]+(-[a-z0-9]+)*$`

### Commits (Conventional Commits + código de tarea)

```
<tipo>(<ámbito>): <resumen en imperativo, minúsculas> [REA-<n>]
```

- Ámbitos: `web`, `mobile`, `core`, `api`, `ui`, `repo`, `agents`, `docs`.
- Ejemplo: `feat(web): add reading status selector [REA-12]`
- Validado por `.githooks/commit-msg`.

### Activar los hooks (una vez por clon)

```bash
git config core.hooksPath .githooks
```

## 5. Stack técnico (objetivo)

- Monorepo **pnpm workspaces + Turborepo**, **TypeScript estricto** en todo.
- `apps/web`: React + Vite + React Router + TanStack Query.
- `apps/mobile`: Expo (React Native) + Expo Router — fase 2.
- `packages/core`: modelos de dominio, esquemas Zod, reglas de negocio, hooks de datos. **Sin dependencias de DOM ni de React Native.**
- `packages/api`: cliente de backend y de catálogo de libros (Open Library / Google Books).
- Tests: Vitest + Testing Library (web), Jest + RNTL (mobile).
- Calidad: ESLint + Prettier; `pnpm lint`, `pnpm typecheck`, `pnpm test` deben pasar antes de pedir revisión.
- Node **>= 20 LTS** (ver `.nvmrc`).

## 6. Reglas de código comunes

- La lógica de negocio va en `packages/core`, nunca duplicada en `apps/*`.
- Componentes funcionales y hooks; nada de clases.
- Sin `any` ni `@ts-ignore` sin comentario justificativo.
- Toda funcionalidad nueva incluye tests; todo fix incluye un test que reproduzca el bug.
- Accesibilidad básica obligatoria en UI (roles, labels, foco, contraste).
- Nunca commitear secretos: variables en `.env.local` (ignorado) y documentadas en `.env.example`.

## 7. Definition of Done

1. Cumple todos los criterios de aceptación de la spec.
2. `pnpm lint && pnpm typecheck && pnpm test` en verde.
3. Codex ha dejado `Veredicto: APPROVED` en `docs/reviews/REA-<n>.md` sobre el último commit de código.
4. PR abierta contra `main` con enlace a spec y review.
