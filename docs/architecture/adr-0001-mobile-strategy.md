# ADR-0001 — Estrategia para la versión móvil

- **Estado:** Aceptada (2026-12-08)
- **Fecha:** 2026-12-08

## Contexto

Reader se construye primero como web en React. Queremos una versión móvil sin reescribir la lógica
y con experiencia nativa razonable (listas fluidas, escaneo de ISBN con cámara, notificaciones de
recordatorio de lectura, uso offline).

## Opciones

| Opción | Reutilización | Experiencia nativa | Coste | Comentario |
|--------|---------------|--------------------|-------|------------|
| **A. PWA** (la web instalable) | 100 % | Baja-media | Muy bajo | Sin presencia real en App Store; cámara/notificaciones limitadas en iOS |
| **B. Capacitor** (envolver la web) | ~95 % | Media | Bajo | Rápido de publicar, pero es una web dentro de un WebView |
| **C. Expo / React Native + monorepo compartido** | Lógica, tipos, datos ~60-70 % (UI aparte) | Alta | Medio | Mismo lenguaje y modelo mental (React + TS); UI nativa |
| D. Nativo (Swift/Kotlin) | 0 % | Máxima | Alto | No compensa para este producto |

## Decisión propuesta

**Opción C: monorepo con Expo (React Native) para móvil**, preparado desde el día 1, con la web como PWA
básica mientras la app móvil no existe.

```
reader/
├─ apps/
│  ├─ web/        React + Vite (+ PWA manifest)
│  └─ mobile/     Expo + Expo Router            ← fase 2
├─ packages/
│  ├─ core/       dominio: Book, ReadingEntry, ReadingStatus, reglas, esquemas Zod, hooks de datos
│  ├─ api/        cliente backend + catálogo (Open Library / Google Books)
│  └─ config/     tsconfig, eslint, prettier compartidos
├─ turbo.json
└─ pnpm-workspace.yaml
```

Claves para que funcione:

1. `packages/core` sin dependencias de DOM ni React Native: lo comparten web y móvil tal cual.
2. Datos con TanStack Query en `packages/core` → mismos hooks (`useLibrary`, `useUpdateStatus`…) en ambas apps.
3. Backend gestionado: **Supabase** — auth, Postgres con RLS, SDK JS válido en web y RN — para no
   mantener servidor propio.
4. La UI se escribe dos veces (DOM vs componentes nativos), pero es la parte delgada; si más adelante
   interesa compartir UI, se puede evaluar Tamagui o React Native Web.

## Consecuencias

- (+) Una sola base de lógica y tipos; móvil con experiencia nativa y publicable en las stores.
- (+) Cursor trabaja con el mismo stack en todo el repo.
- (−) Más configuración inicial (monorepo, Turborepo, Metro con workspaces).
- (−) Requiere Node ≥ 20 (el equipo local tiene Node 18 → actualizar).

## Fases

1. **Fase 1 — Web MVP:** monorepo, `core`, `api`, `apps/web` (buscar libro, añadir con estado, cambiar estado, listas por estado).
2. **Fase 2 — Móvil:** `apps/mobile` con Expo reutilizando `core`/`api`; escaneo ISBN.
3. **Fase 3:** offline, estadísticas/objetivos de lectura, notificaciones.
