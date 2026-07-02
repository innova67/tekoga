# Tekoga

> Vender el martillo, no ser el carpintero.

SaaS B2B para agencias inmobiliarias de Bolivia: sitio web white-label con búsqueda geoespacial, tours 3D (Gaussian Splatting), gestión de listings, leads y analytics. Mercado inicial: Santa Cruz de la Sierra.

## Planificación

- 🗺️ **[ROADMAP.md](ROADMAP.md)** — fases M0–M4, criterios de salida y riesgos
- 📋 [Project "lanzamiento"](https://github.com/users/innova67/projects/1) — tablero de trabajo
- 🎯 [Milestones](https://github.com/innova67/tekoga/milestones) · [Issues](https://github.com/innova67/tekoga/issues)

## Stack

Next.js 15 (App Router) · Supabase (Postgres + PostGIS) · Better Auth · Cloudflare R2 · Mux · Upstash Redis · Railway · Vast.ai GPU

## Estructura del monorepo

```
apps/
  web/          # Next.js — portales white-label + dashboard de agencias
packages/
  ui/           # Componentes compartidos (shadcn/ui)
  eslint-config/
  typescript-config/
```

## Desarrollo

```bash
pnpm install
pnpm dev        # turbo dev
pnpm lint       # turbo lint
pnpm typecheck  # turbo typecheck
pnpm build      # turbo build
```

Requiere Node >= 20 y pnpm 10.

### Agregar componentes shadcn/ui

```bash
pnpm dlx shadcn@latest add button -c apps/web
```

Los componentes se colocan en `packages/ui/src/components` y se importan así:

```tsx
import { Button } from "@workspace/ui/components/button";
```
