# Roadmap — Tekoga

> SaaS B2B para agencias inmobiliarias de Bolivia: sitio web white-label, gestión de listings, tours 3D, leads y analytics.
> Mercado inicial: Santa Cruz de la Sierra.

**Posicionamiento: vender el martillo, no ser el carpintero.** Tekoga no opera un marketplace B2C que compita con sus clientes — les vende las herramientas para que ellos vendan mejor. La agencia es la que da la cara; Tekoga es la plataforma detrás.

Este roadmap organiza el desarrollo en **5 milestones (M0–M4)**. Cada milestone tiene un objetivo, entregables y un **criterio de salida medible**: no se avanza a la siguiente fase si las métricas de la anterior no se cumplen.

📋 Seguimiento: [GitHub Project "lanzamiento"](https://github.com/users/innova67/projects/1) · [Milestones](https://github.com/innova67/tekoga/milestones) · [Issues](https://github.com/innova67/tekoga/issues)

> 📦 **Nota de pivot (jul 2026):** el marketplace B2C original quedó archivado (issues #3, #14–#18, #25, #26, #31, cerrados como *not planned* con label `archivado`). Si algún día vuelve al roadmap, se reabren desde ahí.

---

## Principios de ejecución

1. **B2B puro.** El cliente es la agencia. Nada de features que pongan a Tekoga a competir por el usuario final contra sus propios clientes.
2. **Validar antes de construir.** Acuerdo con la agencia ancla + waitlist de 5 agencias con entrevistas *antes* del primer feature. Si no funciona con 1 agencia, no funcionará con 100.
3. **El cobro no es un detalle.** En Bolivia no hay Stripe: la estrategia de cobros (QR, transferencia, pasarela local) se define en M0, no cuando llegue la primera factura.
4. **El diferenciador se muestra desde el día 1.** Los tours 3D son el argumento de venta B2B — una demo manual de 5 propiedades entra en M1, no en el mes 7. El pipeline automatizado sí puede esperar.
5. **Potenciar los canales que la agencia ya usa.** Facebook y WhatsApp no son el enemigo: son canales de distribución del contenido gestionado en Tekoga (sindicación).
6. **Ejecutar rápido > ejecutar perfecto.** Un solo dev: TypeScript strict, código documentado, cero over-engineering.

---

## M0 — Validación y Setup (Semanas 1–2)

**Objetivo:** validar que las agencias pagarían por el martillo, y dejar la infraestructura lista.

| Entregable | Detalle |
|---|---|
| Acuerdo agencia ancla | Condiciones, precio (o gratuidad explícita), compromiso de 50 listings |
| Estrategia de cobros | Mecanismo definido y probado: QR Simple / transferencia / pasarela local |
| Waitlist B2B | Landing B2B + 5 agencias en waitlist con entrevistas de descubrimiento |
| Dominios y marca | tekoga.com / tekoga.bo registrados, trámite SENAPI iniciado |
| Infraestructura | Supabase, R2, Railway, Cloudflare provisionados; CI/CD funcionando |

**Criterio de salida:** acuerdo ancla firmado + mecanismo de cobro definido + 5 agencias en waitlist con entrevistas documentadas que ordenen las prioridades de M2.

## M1 — Foundation (Mes 1–2)

**Objetivo:** núcleo funcional con datos reales — la agencia ancla cargando listings al final del mes 2.

| Entregable | Detalle |
|---|---|
| Schema PostGIS | orgs, users, properties, media, plans; expiración de listings desde el diseño |
| Auth | Better Auth: organizaciones, roles, 2FA; políticas RLS por organización |
| Media | Upload de imágenes a R2 con presigned URLs y optimización |
| CRUD listings | Alta/edición de propiedades + dashboard mínimo de agencia |
| Datos reales | 50 listings de la agencia ancla cargados |
| **Piloto 3D** | 5 tours Gaussian Splat procesados manualmente — material de venta y demo |

**Criterio de salida:** agencia ancla usando el dashboard con 50 listings reales + 5 tours 3D demo listos para mostrar a la waitlist.

## M2 — Portal de Agencia white-label (Mes 3–4)

**Objetivo:** el producto núcleo — cada agencia con su sitio profesional publicado y generando leads.

| Entregable | Detalle |
|---|---|
| Sitio white-label | agencia.tekoga.com (o dominio propio): branding, logo, colores de la agencia |
| Búsqueda + detalle | Mapa Leaflet + PostGIS, filtros y páginas de listing SSR dentro del sitio de cada agencia |
| SEO de la agencia | OpenGraph + JSON-LD + sitemap por tenant — Google posiciona a la agencia, no a Tekoga |
| Leads | Contacto directo (WhatsApp deep link) registrado y visible en el dashboard |
| Viewer 3D | Tours demo embebidos con Three.js en el portal |
| Analytics | Eventos por tenant: visitas al portal, leads, agencias activas |

**Criterio de salida:** portal de la agencia ancla publicado, indexando en Google y recibiendo leads reales medibles.

## M3 — Monetización (Mes 5–6)

**Objetivo:** primer MRR real. *Solo se ejecuta si M2 cumple sus métricas.*

| Entregable | Detalle |
|---|---|
| Planes y límites | 4 tiers (Free/Starter/Pro/Enterprise) con enforcement por tier |
| Cobros | Fase 1: QR/manual con conciliación; automatizar después |
| Dashboard agencias | Analytics de leads y rendimiento por listing (funnel hasta cierre) |
| Video | Mux: HLS adaptativo + thumbnails |
| Sindicación | Publicar listings a Facebook/WhatsApp desde el dashboard, con atribución de leads |

**Criterio de salida:** ≥3 agencias pagando · churn mensual < 10% · ciclo de cobro operando sin fricción.
*Nota: proyectar MRR sin contar a la agencia ancla a tarifa plena.*

## M4 — Diferenciación (Mes 7+)

**Objetivo:** moats técnicos B2B. *Solo se ejecuta si M3 cumple sus métricas.*

| Entregable | Detalle |
|---|---|
| Pipeline 3D self-service | Cola de procesamiento en Vast.ai, $15/splat |
| Protocolo de captura | Guía + flujo de reprocesamiento (el costo real es humano, no GPU) |
| AVM | Reportes de valuación por comparables — herramienta de venta para el agente |
| CRM | Chat in-app y gestión del funnel de leads de la agencia |

**Criterio de salida:** 10 agencias · $1500 MRR · tours 3D generándose sin intervención manual.

---

## Archivado (pivot B2B — jul 2026)

Funcionalidad de marketplace B2C fuera del roadmap para no competir con los clientes:

- Búsqueda pública centralizada, filtros y páginas de listing de Tekoga (#14, #15, #16)
- SEO barrial a nombre de Tekoga (#17) — el SEO ahora posiciona el sitio de cada agencia
- Contacto/leads del marketplace (#18) — reconvertido al portal de agencia (#35)
- Smoke test de demanda B2C (#3) — reemplazado por waitlist B2B (#32)
- Listings destacados en home (#25) y verificación con badge (#26)
- App móvil B2C (#31)

## Riesgos vigilados

| Riesgo | Mitigación activa |
|---|---|
| Agencias no pagan por herramientas (inercia Facebook/WhatsApp) | Entrevistas en M0 antes de construir; sindicación potencia sus canales en vez de reemplazarlos |
| Cobro recurrente en Bolivia | Resuelto en M0, no post-launch |
| Dependencia comercial de la agencia ancla | Waitlist de 5 agencias desde M0; el producto no se diseña a medida de una sola |
| Listings fantasma / datos viejos | Expiración desde el schema (M1) — el portal de la agencia pierde valor con datos muertos |
| Costos GPU / captura 3D | Piloto manual en M1 mide el costo real del pipeline antes de venderlo |
| Bus factor = 1 | Docs + TypeScript strict; evaluar apoyo dev en M3 |

## Stack

Next.js 15 (App Router) · Supabase (Postgres + PostGIS) · Better Auth · Cloudflare R2 · Mux · Upstash Redis · Railway · Vast.ai GPU · Turborepo + pnpm
