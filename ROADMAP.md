# Roadmap — Tekoga

> Marketplace inmobiliario para Bolivia con tours 3D, búsqueda geoespacial y herramientas para agencias.
> Mercado inicial: Santa Cruz de la Sierra.

Este roadmap organiza el desarrollo en **5 milestones (M0–M4)**. Cada milestone tiene un objetivo, entregables y un **criterio de salida medible**: no se avanza a la siguiente fase si las métricas de la anterior no se cumplen.

📋 Seguimiento: [GitHub Project "lanzamiento"](https://github.com/users/innova67/projects/1) · [Milestones](https://github.com/innova67/tekoga/milestones) · [Issues](https://github.com/innova67/tekoga/issues)

---

## Principios de ejecución

1. **Validar antes de construir.** El smoke test de demanda y el acuerdo con la agencia ancla van *antes* del primer feature. Si no funciona con 1 agencia, no funcionará con 100.
2. **El cobro no es un detalle.** En Bolivia no hay Stripe: la estrategia de cobros (QR, transferencia, pasarela local) se define en M0, no cuando llegue la primera factura.
3. **El diferenciador se muestra desde el día 1.** Los tours 3D son la propuesta de valor única — una demo manual de 5 propiedades entra en M1, no en el mes 7. El pipeline automatizado sí puede esperar.
4. **Datos frescos o nada.** Los listings fantasma matan la confianza, que es el diferenciador frente a Facebook. Expiración y verificación se diseñan desde el schema.
5. **Ejecutar rápido > ejecutar perfecto.** Un solo dev: TypeScript strict, código documentado, cero over-engineering.

---

## M0 — Validación y Setup (Semanas 1–2)

**Objetivo:** validar demanda y oferta con inversión mínima, y dejar la infraestructura lista para desarrollar.

| Entregable | Detalle |
|---|---|
| Acuerdo agencia ancla | Condiciones, precio (o gratuidad explícita), compromiso de 50 listings |
| Estrategia de cobros | Mecanismo definido y probado: QR Simple / transferencia / pasarela local |
| Smoke test de demanda | Landing "próximamente" + waitlist + $50–100 en ads geolocalizados |
| Dominios y marca | tekoga.com / tekoga.bo registrados, trámite SENAPI iniciado |
| Infraestructura | Supabase, R2, Railway, Cloudflare provisionados; CI/CD funcionando |

**Criterio de salida:** acuerdo ancla firmado + mecanismo de cobro definido + ≥50 registros en waitlist (o señal equivalente de demanda).

## M1 — Foundation (Mes 1–2)

**Objetivo:** núcleo funcional con datos reales — la agencia ancla cargando listings al final del mes 2.

| Entregable | Detalle |
|---|---|
| Schema PostGIS | orgs, users, properties, media, plans; expiración de listings desde el diseño |
| Auth | Better Auth: organizaciones, roles, 2FA; políticas RLS por organización |
| Media | Upload de imágenes a R2 con presigned URLs y optimización |
| CRUD listings | Alta/edición de propiedades + dashboard mínimo de agencia |
| Datos reales | 50 listings de la agencia ancla cargados |
| **Piloto 3D** | 5 tours Gaussian Splat procesados manualmente — material de venta y PR |

**Criterio de salida:** agencia ancla usando el dashboard con 50 listings reales + 5 tours 3D demo visibles.

## M2 — Marketplace (Mes 3–4) — *Launch público*

**Objetivo:** abrir al público y validar demanda real.

| Entregable | Detalle |
|---|---|
| Búsqueda geoespacial | Mapa Leaflet + PostGIS en tiempo real |
| Filtros avanzados | Precio, zona, m², dormitorios, tipo de propiedad |
| Página de listing | SSR, metadata SEO, fotos, mapa, contacto |
| SEO barrial | Landings dedicadas: Equipetrol, Urubó, Las Palmas… |
| Leads | Contacto directo (WhatsApp deep link) con tracking |
| Viewer 3D | Tours demo embebidos con Three.js |
| Analytics | Eventos y métricas de validación (MAU, contactos/listing) |

**Criterio de salida:** 200 MAU · 100 listings activos · ratio contactos/listing > 0.3.

## M3 — Monetización (Mes 5–6)

**Objetivo:** primer MRR real. *Solo se ejecuta si M2 cumple sus métricas.*

| Entregable | Detalle |
|---|---|
| Planes y límites | 4 tiers (Free/Starter/Pro/Enterprise) con enforcement por tier |
| Cobros | Fase 1: QR/manual con conciliación; automatizar después |
| Dashboard agencias | Analytics de leads y rendimiento por listing |
| Video | Mux: HLS adaptativo + thumbnails |
| Destacados | Slots rotativos en home (max 8) |
| Verificación | Proceso de verificación de propiedades + badge |

**Criterio de salida:** 1000 MAU · ≥3 agencias pagando · churn mensual < 10%.
*Nota: proyectar MRR sin contar a la agencia ancla a tarifa plena.*

## M4 — Diferenciación (Mes 7+)

**Objetivo:** moats técnicos. *Solo se ejecuta si M3 cumple sus métricas.*

| Entregable | Detalle |
|---|---|
| Pipeline 3D self-service | Cola de procesamiento en Vast.ai, $15/splat |
| Protocolo de captura | Guía + flujo de reprocesamiento (el costo real es humano, no GPU) |
| AVM | Reportes de valuación por comparables |
| CRM | Chat in-app para agencias |
| Mobile | App con Expo |

**Criterio de salida:** 5000 MAU · 10 agencias · $1500 MRR · 1 tour 3D viral.

---

## Riesgos vigilados

| Riesgo | Mitigación activa |
|---|---|
| Mercado no adopta (inercia Facebook/WhatsApp) | Smoke test en M0; validar con ancla antes de escalar; plan B: white-label B2B |
| Cobro recurrente en Bolivia | Resuelto en M0, no post-launch |
| Dependencia comercial de la agencia ancla | Waitlist de 5 agencias desde M0; el producto no se diseña a medida de una sola |
| Listings fantasma / datos viejos | Expiración + verificación desde el schema (M1) |
| Costos GPU / captura 3D | Piloto manual en M1 mide el costo real del pipeline antes de venderlo |
| Bus factor = 1 | Docs + TypeScript strict; evaluar apoyo dev en M3 |

## Stack

Next.js 15 (App Router) · Supabase (Postgres + PostGIS) · Better Auth · Cloudflare R2 · Mux · Upstash Redis · Railway · Vast.ai GPU · Turborepo + pnpm
