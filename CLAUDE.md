# CLAUDE.md — Kala Platform

> Este archivo lo lee Claude Code automáticamente al abrir el repo. Es el contexto operativo que mantiene la consistencia entre sesiones de desarrollo. Mantenlo corto, denso y actualizado.

---

## 1. Qué estás construyendo

**Kala** es una plataforma de mantenimiento automatizado de software para agencias de desarrollo nearshore. Procesa tickets en lenguaje natural y entrega Pull Requests revisables en GitHub/GitLab.

- **Cliente:** agencias boutique de desarrollo, 15-80 empleados, stack JS/TS, HQ Colombia, clientes US/Canadá/Europa.
- **Producto v1:** procesa solo Tipo A (UI/copy) y Tipo B (bugs lógicos pequeños).
- **Diferenciador:** 6 capacidades como bundle — auto-discovery, self-healing, preview visual, multi-PR, knowledge base por cliente, dashboard utilización facturable.
- **Equipo:** 2 fundadores + 1 AI/LLM engineer (hire M2-M3). **Claude Code es el 4° miembro del equipo.**

Para contexto profundo lee `docs/ARCHITECTURE.md`. Para una capacidad específica lee `docs/capabilities/CAPABILITY_N.md`.

---

## 2. Reglas de oro para Claude Code en este repo

**Nunca asumas. Siempre verifica.**

1. **No inventes paths.** Si no sabes dónde va un archivo, busca en el árbol primero (`find . -type d -name "..."` o `ls` recursivo).
2. **No reescribas código existente sin pedirlo.** Si el usuario te pide "agrega X", agrega X. No refactores Y mientras estás ahí.
3. **No agregues dependencias sin justificarlo.** Cada `pnpm add` se discute. Esta es una decisión, no una conveniencia.
4. **No toques estos directorios sin permiso explícito:**
   - `infra/` — infraestructura como código
   - `migrations/` — migraciones de base de datos
   - `secrets/` — nunca, jamás
   - `apps/agent-runtime/prompts/` — prompts del agente productivo (paquete 2)
5. **Si dudas, pregunta.** Una pregunta antes vale 10 reverts después.

---

## 3. Stack tecnológico fijado

No proponer alternativas a estos sin discusión previa con los fundadores.

| Capa | Tecnología | Versión |
|---|---|---|
| Lenguaje principal | TypeScript | 5.4+ |
| Runtime | Node.js | 20 LTS |
| Package manager | pnpm | 9.x |
| Build orchestration | Turborepo | última estable |
| Frontend | Next.js | 14 (App Router) |
| Styling | Tailwind CSS | 3.4+ |
| API framework | Fastify | 4.x |
| Auth | Auth.js (NextAuth v5) | beta estable más reciente |
| ORM | Drizzle ORM + drizzle-kit | última estable |
| Orquestador de agentes | LangGraph (JS) | última estable |
| Base de datos | PostgreSQL | 16 |
| Vector store | pgvector (extensión de Postgres) | 0.7+ |
| Queue | BullMQ + Redis | última estable |
| Preview engine | Playwright + Docker | última estable |
| LLM productivo | Claude Sonnet 4 vía API | `claude-sonnet-4` |
| Observability | Sentry + Datadog | n/a |
| Hosting | AWS (Fargate + RDS + ElastiCache) | n/a |

**No usar:**
- npm o yarn classic — el repo está estandarizado en pnpm. Si Claude Code ve `npm install` o `yarn install` en propuestas, debe usar `pnpm install`.
- Prisma — el equipo decidió Drizzle por queries SQL-first y mejor soporte pgvector.
- Clerk, WorkOS u otros auth managed en v1 — costo no escala para multi-tenant. Migración a WorkOS evaluada para Year 2 si entramos a enterprise.
- Frameworks "alternativos" sin acuerdo (no Remix, no SvelteKit, no Bun, no Deno).
- Vector DBs dedicadas en v1 (no Pinecone, no Weaviate). pgvector es suficiente.
- Fine-tuning propio en v1.

---

## 4. Estructura del monorepo

```
kala/
├── apps/
│   ├── web/                  # Next.js — dashboard de agencias y managing partners
│   ├── api/                  # Fastify — API REST + webhooks
│   ├── agent-runtime/        # Orquestador LangGraph — procesa tickets
│   └── preview-engine/       # Playwright dockerizado — genera screenshots
├── packages/
│   ├── db/                   # Esquemas Drizzle + migraciones
│   ├── shared/               # Tipos compartidos, utils, validadores Zod
│   ├── llm/                  # Capa de abstracción sobre Claude/OpenAI
│   ├── git-providers/        # Adaptadores GitHub/GitLab
│   └── audit/                # Sistema de audit log
├── docs/
│   ├── ARCHITECTURE.md       # Doc maestro de arquitectura
│   ├── capabilities/         # Una doc por cada una de las 6 capacidades
│   ├── decisions/            # ADRs — Architecture Decision Records
│   └── runbooks/             # Guías operativas
├── infra/                    # Terraform / Pulumi (no tocar sin permiso)
├── migrations/               # Migraciones SQL (no tocar sin permiso)
├── CLAUDE.md                 # Este archivo
├── turbo.json                # Configuración de Turborepo (task orchestration + cache)
├── pnpm-workspace.yaml       # Definición de workspaces para pnpm
└── package.json              # Root package.json
```

---

## 5. Comandos comunes (memorízalos)

> **Todos los comandos usan `pnpm`.** El repo está estandarizado en pnpm + Turborepo. Si ves `npm run X` o `yarn X` en algún script viejo, repórtalo.

### Desarrollo local
```bash
pnpm dev                      # Turborepo levanta todo el stack en paralelo
pnpm dev --filter=web         # Solo Next.js
pnpm dev --filter=api         # Solo Fastify API
pnpm dev --filter=agent-runtime  # Solo agent-runtime
pnpm dev:infra                # Levanta Postgres + Redis en Docker (docker-compose)
```

### Calidad de código (con caching de Turborepo)
```bash
pnpm lint                     # ESLint en todos los workspaces (cacheable)
pnpm typecheck                # tsc --noEmit en todos los workspaces (cacheable)
pnpm test                     # Vitest en todos los workspaces (cacheable)
pnpm test:e2e                 # Playwright E2E
pnpm format                   # Prettier
```

### Base de datos
```bash
pnpm db:generate              # Generar migración desde cambios en schema (drizzle-kit)
pnpm db:migrate               # Aplicar migraciones pendientes
pnpm db:seed                  # Seed de datos de desarrollo
pnpm db:studio                # Drizzle Studio (GUI para inspeccionar DB)
```

### Antes de cada commit
```bash
pnpm check                    # Ejecuta lint + typecheck + test + build (Turborepo cachea lo que no cambió)
```

### Gestión de dependencias
```bash
pnpm add <pkg> --filter=<workspace>     # Agregar dep a un workspace específico
pnpm add -w <pkg>                       # Agregar dep al root (raro, solo dev tools)
pnpm add -D <pkg> --filter=<workspace>  # Dev dependency
```

**Recordatorio:** agregar dependencias requiere discusión previa (regla 3 de la sección 2).

---

## 6. Convenciones de código

**Naming:**
- Archivos: `kebab-case.ts` (excepto componentes React, que usan `PascalCase.tsx`).
- Variables, funciones: `camelCase`.
- Constantes globales: `SCREAMING_SNAKE_CASE`.
- Tipos e interfaces TS: `PascalCase`. **No prefijar interfaces con `I`** (no `IUser`, sí `User`).
- Tablas DB: `snake_case_plural` (ej: `pull_requests`, `knowledge_base_entries`).

**Imports:**
- Usar imports absolutos con alias: `@kala/shared`, `@kala/db`. Nunca `../../../`.
- Agrupar imports en este orden: builtins de Node → externos → internos (`@kala/*`) → relativos.

**Errores:**
- No silenciar errores con `try { ... } catch { /* nada */ }`.
- Crear clases de error tipadas en `@kala/shared/errors`.
- Los errores que cruzan el límite del agente al usuario deben ser **legibles por humanos** y traducirse a español/inglés en la capa de presentación.

**Async:**
- Preferir `async/await` sobre `.then()`.
- Nunca usar callbacks salvo en APIs de librerías que no dan otra opción.

**Comentarios:**
- Comentar **el porqué**, no el qué. El código dice qué hace.
- JSDoc obligatorio en funciones públicas exportadas de un package.

---

## 7. Testing strategy

**Cobertura objetivo:** 60% en v1. No persigas 90%, persigue tests que importan.

**Qué se testea siempre:**
- Filtros de scope (rechazar tickets fuera de alcance) — `apps/agent-runtime/scope-filter/*.test.ts`.
- Reglas de seguridad (no tocar /auth, /payment) — tests deben fallar fuerte si se rompen.
- Aislamiento multi-tenant (workspace A no puede leer datos de workspace B).
- Lógica de billing y métricas (Capacidad 6) — el ROI reportado al managing partner debe ser exacto.

**Qué se testea de forma ligera:**
- UI presentacional — un snapshot por componente, sin paranoia.
- Integraciones con servicios externos — mocks por defecto, tests reales en CI con flags.

**Qué no se testea:**
- Wrappers triviales.
- Tipos de TypeScript (eso lo hace tsc).

---

## 8. Cómo procesar tickets con Claude Code

Cuando los fundadores te pidan que construyas una feature, sigue este loop:

1. **Entender:** lee la doc de la capacidad relevante en `docs/capabilities/`.
2. **Planear:** propón un plan corto (5-10 bullets máximo) antes de escribir código. Espera aprobación si el cambio toca > 3 archivos o agrega dependencia.
3. **Construir:** archivo por archivo. Para cambios grandes, sigue un commit lógico por archivo o por subsistema.
4. **Verificar:** corre `pnpm check` antes de declarar terminado.
5. **Documentar:** si tomas una decisión arquitectónica no trivial, agrega un ADR a `docs/decisions/`.

**Plantilla de plan (cópiala cuando propongas trabajo):**

```
## Plan

**Objetivo:** [una línea]

**Archivos a modificar/crear:**
- `path/to/file1.ts` — [qué cambia]
- `path/to/file2.ts` — [qué cambia]

**Dependencias nuevas:** [ninguna / `pnpm add xxx --filter=<workspace>` porque ...]

**Tests:**
- [qué tests escribo]

**Riesgos:**
- [qué podría romper]

**Tiempo estimado:** [pequeño/medio/grande]
```

---

## 9. Lo que NO estás autorizado a hacer

- No crear cuentas en servicios externos.
- No commitear secretos. Si encuentras uno en el código (key de API, password), **alerta inmediatamente** y no lo commitees.
- No modificar `package.json` para subir versiones mayores sin discusión.
- No deshabilitar tests que fallan ("skip" sin justificación).
- No introducir patrones nuevos (state management, routing, etc.) sin discusión.
- No usar `any` en TypeScript sin un comentario `// reason: ...` que justifique.
- No tocar el código del agente productivo (`apps/agent-runtime/prompts/`) desde este paquete — eso vive en el paquete 2.

---

## 10. Roadmap por mes (resumen del PDD v2.0)

| Mes | Foco |
|---|---|
| M1 | Infra base + Tipo A + Capacidad 1 (Auto-discovery) |
| M2 | Tipo B + Capacidad 3 (Preview visual) + Multi-tenancy básica |
| M3 | Capacidad 2 (Self-healing) + Capacidad 5 base (KB read-only) |
| M4 | Capacidad 5 completa + Capacidad 6 base — **Gate 1** |
| M5 | Capacidad 4 (Multi-PR) + refinamiento |
| M6 | Capacidad 6 completa + hardening + pen test — **Gate 2** |

Si Claude Code propone trabajar en una capacidad fuera del mes actual, los fundadores la rechazan o la negocian.

---

## 11. Cuándo escalar al humano

Pregunta antes de proceder cuando:
- Una decisión afecta más de un paquete.
- El cambio agrega o quita una dependencia.
- El cambio modifica el esquema de la base de datos.
- El cambio toca un módulo de seguridad o autenticación.
- Hay ambigüedad razonable sobre la interpretación de un requerimiento.
- El tiempo estimado supera 1-2 horas de trabajo continuo.

---

## 12. Glosario rápido

- **PR:** Pull Request. Output principal del agente Kala.
- **Workspace:** espacio aislado por cliente final de la agencia. Mapea 1:1 a un tenant en la DB.
- **Capacidad:** una de las 6 funcionalidades diferenciadoras del producto.
- **Tipo A/B:** categorías de ticket que el agente sabe procesar en v1.
- **Gate:** punto de decisión binaria (M4, M6, M9, M12) donde se evalúa continuar o pivotar.
- **ADR:** Architecture Decision Record. Documento corto que captura el porqué de una decisión técnica.
- **Agent runtime:** el subsistema (`apps/agent-runtime`) que procesa tickets. Distinto al frontend de operación de la agencia.

---

**Última actualización:** mantén esta línea actualizada. Si modificas este archivo, regístralo en `docs/decisions/`.
