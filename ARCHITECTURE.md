# Kala — Architecture Document

> **Audiencia:** equipo de ingeniería + Claude Code.
> **Propósito:** dar el contexto suficiente para que cualquiera (humano o agente) entienda cómo está construida la plataforma, qué decisiones arquitectónicas se tomaron y por qué.
> **Documentos relacionados:** `CLAUDE.md` (reglas operativas), `docs/capabilities/` (especificación por capacidad), `docs/decisions/` (ADRs).

---

## 1. Vista de 10,000 metros

Kala es una plataforma multi-tenant que recibe **tickets en lenguaje natural** y produce **Pull Requests revisables** en repositorios de los clientes finales de la agencia.

El flujo conceptual de un ticket:

```
[Usuario de agencia]
     |
     v
Ticket en lenguaje natural -----> [API Gateway]
                                       |
                                       v
                                 [Queue (BullMQ)]
                                       |
                                       v
                                 [Agent Runtime]
                                  |   |   |   |
                                  v   v   v   v
                       [Scope]  [RAG] [LLM] [Tools]
                                  |   |   |   |
                                  v   v   v   v
                                 [Generación + Self-healing]
                                       |
                                       v
                                 [Preview Engine] (si aplica)
                                       |
                                       v
                                 [Git Provider] (GitHub/GitLab)
                                       |
                                       v
                                 PR abierto con preview adjunto
                                       |
                                       v
                            [Dev senior revisa y mergea]
                                       |
                                       v
                              [Audit + KB + Métricas]
```

Cada paso del flujo es un módulo independiente con interfaz tipada. El acoplamiento es por contratos TypeScript, no por implementación.

---

## 2. Principios de diseño

Ordenados por prioridad. Si dos chocan, gana el de mayor prioridad.

1. **Seguridad multi-tenant es no-negociable.** Un workspace nunca lee datos de otro. Tests explícitos. Pen test en M6.
2. **Determinismo donde se pueda, no-determinismo controlado donde no.** El LLM es no-determinista. Todo lo demás (filtros, audit, billing) debe ser determinista y testeable.
3. **Audit todo. Olvida nada.** Cada acción del agente queda registrada. Es la base del dashboard ejecutivo (Capacidad 6) y de la confianza del cliente.
4. **Degradación elegante.** Si una capacidad falla (ej: preview visual), el sistema NO bloquea el ticket — degrada y sigue (ej: muestra diff de código).
5. **Costo controlado por diseño.** Cada llamada al LLM tiene un budget. Cada workspace tiene cuotas. Sin esto, el unit economics se rompe.
6. **Reversibilidad.** El agente abre PRs, no mergea. El humano siempre tiene la última palabra.
7. **Modular para que Anthropic no nos atrape.** La capa de LLM es una interfaz, no un acoplamiento. Cambiar de Claude a GPT-5 debe ser un PR de 1 día, no de 2 meses.

---

## 3. Vista de componentes

### 3.1 `apps/web` — Dashboard

Next.js 14 (App Router). Tres audiencias:

- **Operador de agencia** (CTO, dev senior): UI para crear tickets, ver PRs, gestionar workspaces, editar Knowledge Base.
- **Managing partner**: dashboard ejecutivo (Capacidad 6) — métricas de utilización facturable, ROI, top clientes.
- **Cliente final de la agencia** (acceso limitado): puede aprobar tickets vía preview visual, ver historial de cambios en su producto.

Autenticación: **Auth.js (NextAuth v5)** con strategy de credentials + magic link. Multi-tenancy se implementa con campo `current_organization_id` en sesión + middleware que valida acceso. Roles por workspace: `owner`, `admin`, `developer`, `client_viewer`.

Decisión documentada: se descartó Clerk por costo no escalable en multi-tenant (cada agencia tiene 5-25 usuarios, Clerk cobra por MAU). Si en Year 2 entramos a enterprise con SSO/SAML, se evalúa migración a WorkOS (Auth.js → WorkOS es migración relativamente directa).

### 3.2 `apps/api` — API REST + Webhooks

Fastify + Zod para validación. Endpoints principales:

- `POST /v1/tickets` — crear ticket (también vía webhook desde Linear/Jira).
- `GET /v1/tickets/:id` — estado y resultado.
- `POST /v1/webhooks/github` — recibir eventos de PR (merged, closed, comments).
- `GET /v1/workspaces/:id/knowledge-base` — leer KB del cliente.
- `PUT /v1/workspaces/:id/knowledge-base` — editar KB.
- `GET /v1/workspaces/:id/metrics` — métricas para dashboard.

Autenticación: JWT con claims de workspace. Middleware obligatorio que valida `workspace_id` en cada query a la DB.

### 3.3 `apps/agent-runtime` — Orquestador

LangGraph en TypeScript. Estados del grafo de procesamiento de un ticket:

```
[recibido]
   -> [analizado por scope filter]
       -> RECHAZADO -> [notificar usuario]
       -> ACEPTADO ->
   [recuperar contexto] (RAG sobre codebase + KB)
       -> [generar plan]
       -> [ejecutar generación de código]
       -> [correr tests]
           -> PASAN -> siguiente
           -> FALLAN -> [self-healing, max 3 ciclos] -> siguiente
       -> [generar preview visual si UI]
       -> [abrir PR]
       -> [notificar usuarios + actualizar audit]
```

Cada nodo del grafo es una función tipada con input/output. Errores son explícitos, no excepciones silenciosas.

**Importante:** los prompts productivos NO viven aquí. Viven en `apps/agent-runtime/prompts/` que es el paquete 2 de esta documentación. El orquestador los **carga**, no los define.

### 3.4 `apps/preview-engine` — Renderizado para Capacidad 3

Playwright dockerizado. Endpoint interno:

- `POST /render` — recibe `{branch, files_changed, components_to_render}` → devuelve URLs de screenshots.

Aislamiento por workspace: cada render corre en un contenedor efímero, sin acceso a otros workspaces. Timeout duro de 60s.

### 3.5 `packages/db` — Esquemas

Drizzle ORM. Esquema completo en sección 4 de este doc.

### 3.6 `packages/llm` — Capa de abstracción

Interfaz `LLMProvider`:

```typescript
interface LLMProvider {
  complete(messages: Message[], opts: LLMOptions): Promise<LLMResponse>;
  embed(text: string): Promise<number[]>;
  estimateCost(messages: Message[]): number;
}
```

Implementaciones:
- `ClaudeProvider` (productivo en v1).
- `OpenAIProvider` (test en M6).

Decisión: NO usar SDK directo en código de negocio. Siempre vía esta capa. Esto es lo que permite cambiar de proveedor en un día.

### 3.7 `packages/git-providers` — Adaptadores

Interfaz `GitProvider`:

```typescript
interface GitProvider {
  cloneRepo(repoId: string, branch: string): Promise<LocalRepoHandle>;
  createBranch(repoId: string, branchName: string, from: string): Promise<void>;
  commitFiles(handle: LocalRepoHandle, files: FileChange[], message: string): Promise<void>;
  openPullRequest(repoId: string, params: PRParams): Promise<PRRef>;
  getFileTree(repoId: string, branch: string): Promise<FileNode[]>;
  readFile(repoId: string, branch: string, path: string): Promise<string>;
}
```

Implementaciones: `GitHubProvider`, `GitLabProvider` en v1. Bitbucket → v1.5.

### 3.8 `packages/audit` — Audit log

Cada evento relevante se persiste en tabla `audit_events`:

- `workspace_id` (siempre).
- `actor` (user_id o `agent:<run_id>`).
- `action` (enum tipado).
- `resource_type`, `resource_id`.
- `payload` (JSON).
- `created_at`.

Retención: 24 meses mínimo. Exportable a CSV/JSON desde el dashboard.

---

## 4. Modelo de datos

Aquí defino las entidades core. El detalle exhaustivo se materializa en `packages/db/schema.ts` cuando se implemente.

### 4.1 Tenancy

- `organizations` — la agencia (Kala client). Tiene billing, plan (Starter/Pro/Scale), límites.
- `users` — pertenecen a una `organization`. Tienen un `role`.
- `workspaces` — uno por **cliente final de la agencia**. **Esta es la unidad de aislamiento multi-tenant.** Una organización tiene N workspaces.
- `workspace_memberships` — qué usuarios pueden ver/editar qué workspaces.

### 4.2 Codebases y contexto

- `codebases` — un repo conectado dentro de un workspace. Atributos: provider (github/gitlab), repo_id, default_branch, last_indexed_at.
- `codebase_index_chunks` — chunks del código con embeddings (pgvector). Para RAG. Reindexación incremental.
- `codebase_conventions` — convenciones auto-detectadas Y editables manualmente (Capacidad 1 + 5).

### 4.3 Knowledge Base (Capacidad 5)

- `kb_entries` — entradas de Knowledge Base por workspace. Tipos: convention, decision, glossary_term, changelog. Cada entrada tiene `auto_generated: boolean` y `last_edited_by`.
- `kb_revisions` — historial de cambios en cada entrada.

### 4.4 Tickets y procesamiento

- `tickets` — ticket original con texto, autor, workspace, codebase(s) objetivo, estado.
- `ticket_runs` — cada intento de procesamiento. Un ticket puede tener varios runs (reintentos manuales). Contiene métricas, costos, ciclos de self-healing.
- `ticket_run_steps` — pasos individuales del grafo LangGraph para debugging.
- `pull_requests` — PRs generados. Estado: open, merged, closed_unmerged. Linkea a ticket_run.

### 4.5 Capacidad 6 — Métricas y billing

- `billable_utilization_events` — eventos que alimentan el dashboard del managing partner: PR generado, PR aceptado sin mod, PR aceptado con mod, PR rechazado, horas equivalentes ahorradas.
- `monthly_workspace_summaries` — agregaciones mensuales pre-computadas por workspace.

### 4.6 Audit

- `audit_events` — ver sección 3.8.

### 4.7 Reglas críticas multi-tenant

**Toda query debe filtrar por `workspace_id` o `organization_id`.** Esto se implementa con:

1. Drizzle middleware que inyecta el filtro automáticamente desde el contexto de request.
2. RLS (Row Level Security) en Postgres como segunda barrera.
3. Tests E2E que intentan acceder cross-tenant y deben fallar.

---

## 5. Decisiones arquitectónicas — Resumen

Estas son las decisiones tomadas. Cada una tendrá su ADR detallado en `docs/decisions/`.

| # | Decisión | Razón |
|---|---|---|
| ADR-001 | Cloud-first, no local-first | On-prem no validado como bloqueador. Mac Mini no escala. |
| ADR-002 | Multi-tenancy desde día 1 | Retrofittear es 3x más caro. |
| ADR-003 | pgvector, no vector DB dedicada | v1 cabe en Postgres. Simplicidad. |
| ADR-004 | Sin fine-tuning propio | Moat = business context, no modelo. |
| ADR-005 | Queue async para tickets | Procesamiento toma 30s-5min. No bloquear usuario. |
| ADR-006 | Claude Max para desarrollo interno | 2x velocidad con disciplina. Permite roadmap agresivo. |
| ADR-007 | Playwright + Docker para preview visual | Capacidad 3 requiere render real. |
| ADR-008 | LangGraph para orquestación | Madurez del framework, soporte TS oficial. |
| ADR-009 | LLM provider como interfaz abstracta | Evitar lock-in con Anthropic. |
| ADR-010 | Drizzle ORM | Type-safe, ligero, queries SQL puras cuando hace falta. Mejor pgvector que Prisma. |
| ADR-011 | Auth.js (NextAuth v5), no Clerk | Multi-tenancy con costo per-MAU no escala. Auth.js es self-hosted y gratis. |
| ADR-012 | pnpm + Turborepo, no npm workspaces | Velocidad de install (2-3x), strict dep resolution, task caching para CI. |
| ADR-013 | BullMQ (Redis), no pg-boss | Jobs pesados (tickets 30s-5min) requieren queue de alto rendimiento. Redis ya está en stack para caching. |

---

## 6. Capacidades como módulos — Especificación de alto nivel

Cada capacidad tiene su propio documento detallado en `docs/capabilities/`. Aquí solo el resumen para que Claude Code sepa qué construir y dónde.

### 6.1 Capacidad 1 — Auto-discovery (M1)
- **Ubicación:** `apps/agent-runtime/discovery/` + jobs en `apps/api/jobs/discovery.ts`.
- **Output:** registros en `codebase_conventions`, `kb_entries` con `auto_generated: true`, índice en `codebase_index_chunks`.
- **DoD:** corre completo en <60min para repo de 50K líneas en Node+React. Probado en 3 repos reales.

### 6.2 Capacidad 2 — Self-healing (M3)
- **Ubicación:** nodo en el grafo de `apps/agent-runtime/graph/nodes/self-heal.ts`.
- **Hard cap:** 3 ciclos. Logging detallado.
- **DoD:** reduce PRs con tests fallidos en >50% medido contra baseline sin self-healing.

### 6.3 Capacidad 3 — Preview visual (M2)
- **Ubicación:** `apps/preview-engine/` + nodo en grafo `apps/agent-runtime/graph/nodes/preview.ts`.
- **DoD:** screenshots para componentes React, light/dark + 2 breakpoints. Degradación: si falla, mostrar diff de código.

### 6.4 Capacidad 4 — Multi-PR coordinado (M5)
- **Ubicación:** `apps/agent-runtime/multi-repo/` + extensión del orquestador.
- **DoD:** Multi-PR funciona para frontend+backend en repos separados. Branch naming alineado. Tests verifican consistencia.

### 6.5 Capacidad 5 — Knowledge Base editable (M3 base, M4 completa)
- **Ubicación:** `apps/web/app/(dashboard)/workspaces/[id]/knowledge-base/` (UI) + `apps/api/routes/knowledge-base.ts` (API).
- **DoD M3:** UI read-only mostrando todo lo auto-detectado.
- **DoD M4:** UI completa de edición con versionado, exportable a markdown.

### 6.6 Capacidad 6 — Dashboard utilización facturable (M4 base, M6 completa)
- **Ubicación:** `apps/web/app/(dashboard)/managing-partner/` + `packages/audit/metrics.ts`.
- **DoD M4:** métricas básicas (PRs procesados, % aceptación, horas ahorradas).
- **DoD M6:** reporte ejecutivo mensual exportable PDF/CSV, top 3 clientes, comparativo mes-a-mes.

---

## 7. Estrategia de testing

### Niveles

1. **Unit:** funciones puras, validadores, transformadores. Vitest.
2. **Integration:** servicios que tocan DB o Redis. Vitest + testcontainers.
3. **E2E:** flujos completos. Playwright.
4. **Multi-tenancy:** suite dedicada que intenta accesos cross-tenant. **Debe fallar fuerte si encuentra una vulnerabilidad.**

### Targets por mes

| Mes | Cobertura | Énfasis |
|---|---|---|
| M1 | 40% | Multi-tenancy + scope filter |
| M3 | 50% | + Self-healing |
| M6 | 60% | + Multi-PR + KB + Dashboard |

### CI

- Cada PR corre `pnpm check` automáticamente.
- Tests E2E en cada PR a `main`.
- Pen test multi-tenant manual en M6 (contratado externamente).

---

## 8. Observabilidad

- **Logs estructurados:** JSON, vía pino. Todo log incluye `workspace_id`, `ticket_run_id` cuando aplica.
- **Métricas:** Datadog. Métricas clave: tiempo de procesamiento por ticket, costo por ticket, % de aceptación de PRs, % de tickets en self-healing.
- **Tracing:** OpenTelemetry vía Datadog. Traza completa desde API request hasta PR abierto.
- **Errores:** Sentry. Cada error tiene contexto de workspace y ticket.

---

## 9. Costos y unit economics — Diseño

Cada ticket tiene un **budget de tokens** definido por su tier:

- Tier Starter: máx 50K tokens por ticket.
- Tier Pro: máx 150K tokens por ticket.
- Tier Scale: máx 300K tokens por ticket.

El orquestador para si el ticket excede el budget y notifica al usuario. Razón: protege el unit economics y evita corridas runaway.

Caching agresivo:
- Embeddings de chunks de codebase: cache permanente, invalidación por commit hash.
- Prompts comunes (system prompts, instrucciones): cache de Anthropic Prompt Caching.

---

## 10. Plan de hardening para M6

Antes del cierre del Gate 2:

- **Pen test multi-tenant** por consultora externa.
- **SAST automático** en cada PR generado por el agente — Semgrep o Snyk Code.
- **Rate limiting** por workspace y por organización.
- **Backup automatizado** de Postgres + verificación de restore.
- **Runbook** de incidentes (qué hacer si un PR del agente causa downtime de un cliente).
- **DPA** (Data Processing Agreement) listo y firmado con primeros clientes.
- **Política de retención de datos** clara y comunicada.

---

## 11. Anti-patrones explícitos

Cosas que NO se hacen en este proyecto:

- **No microservicios prematuros.** Tres apps en el monorepo es lo máximo en v1. Si alguien propone romperlo en más, debe justificarlo en un ADR.
- **No reescribir cuando funciona.** Si el código v1 funciona, no se refactoriza por estética hasta que haya razón.
- **No persiguir 100% de tests.** Persigue 60% que importan.
- **No esconder los costos del LLM.** Cada llamada se loguea con costo estimado.
- **No abstraer prematuramente.** Si vemos un patrón usado 3 veces, abstraemos. Hasta entonces, repetimos.
- **No `any` sin comentario.** Si TypeScript no puede inferir, dejamos `// reason: ...` explicando.

---

## 12. Referencias internas

- `CLAUDE.md` — reglas para Claude Code.
- `docs/capabilities/*` — especificación detallada por capacidad.
- `docs/decisions/*` — ADRs de cada decisión arquitectónica.
- `docs/runbooks/*` — guías operativas.
- `PDD v2.0` — documento de producto (vive fuera del repo, en Notion/Drive).

---

**Última revisión:** este documento se revisa al final de cada gate (M4, M6, M9, M12) o cuando una decisión arquitectónica cambia. Actualizaciones requieren acuerdo de fundadores.
