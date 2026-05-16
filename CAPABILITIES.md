# Kala — Especificación de las 6 capacidades

> Documento de referencia para Claude Code y para los fundadores. Una capacidad por sección. Cada capacidad tiene: qué es, dónde vive en el código, contratos de entrada/salida, criterios de aceptación, y notas de implementación.
>
> **V1 crítico:** este documento da el suficiente contexto para empezar a construir. Detalles finos se agregan en docs específicas por capacidad conforme se construyan (`docs/capabilities/CAPABILITY_1.md`, etc.).

---

## Capacidad 1 — Auto-discovery del codebase (M1)

### Qué es

Cuando una agencia conecta un repositorio nuevo, Kala lo escanea automáticamente y produce en menos de 24 horas (target real: <1 hora) un reporte editable que incluye:

- Convenciones de naming detectadas (variables, archivos, componentes).
- Inventario de librerías y patrones de UI utilizados.
- Áreas marcadas como "no tocar" (auth, payment, security).
- Glosario inicial de términos del negocio extraído de comentarios y nombres de funciones.
- Mapa de tests existentes y cobertura aproximada.

Este reporte se presenta en la UI (Capacidad 5) y se usa como contexto para procesar tickets.

### Ubicación en el código

- `apps/agent-runtime/discovery/` — la lógica de análisis.
- `apps/api/jobs/discovery.ts` — job orquestador.
- Datos en tablas `codebase_conventions`, `kb_entries`, `codebase_index_chunks`.

### Contratos

**Input:** `{ codebase_id, workspace_id }` (la conexión ya está hecha, el clon también).

**Output:** populado en DB. La UI lee de ahí.

### Pasos de la pipeline

1. Clonar repo a un directorio temporal aislado.
2. Detección de stack: leer `package.json`, identificar framework (Next.js, Express, Vue, etc.).
3. Análisis estático con tree-sitter o similar:
   - Listar todos los archivos por extensión.
   - Detectar convención de nombres (camelCase vs snake_case, etc.).
   - Detectar librerías de UI (Tailwind, MUI, Chakra, etc.).
   - Localizar archivos sensibles (`/auth`, `/payment`, `/security`, archivos con `.env`).
4. Extracción de glosario: grep en comentarios + nombres de funciones para términos no técnicos repetidos.
5. Chunking del código + embedding para RAG. Almacenar en `codebase_index_chunks`.
6. Análisis de tests: detectar framework de testing, contar tests por archivo, estimar cobertura sin correr (parsear).
7. Generar resumen ejecutivo (LLM call) que entra como `kb_entries` de tipo `summary`.
8. Marcar `codebases.last_indexed_at = now()`.

### Criterios de aceptación

- Corre completo en menos de 60 minutos para un repo de 50K líneas en Node.js + React.
- Probado en al menos 3 codebases reales antes del cierre M1.
- Output es legible: un dev senior debe entender el reporte en <5 minutos.
- Idempotente: correr de nuevo no duplica entradas. Detecta cambios incrementales por commit hash.

### Notas de implementación

- Usar `git clone --depth=N` para limitar el costo en repos grandes históricamente.
- Reindexación incremental: solo procesar archivos cambiados desde último index.
- Budget de tokens LLM para esta capacidad: 200K por discovery completo. Si excede, log y truncar.

---

## Capacidad 2 — Self-healing en tests fallidos (M3)

### Qué es

Cuando Kala genera un cambio y corre los tests automatizados del repo, si algún test falla, el agente:

1. Analiza el output del test fallido.
2. Razona sobre la causa probable.
3. Reintenta con corrección.

Máximo 3 ciclos. Si después de 3 ciclos los tests siguen fallando, el sistema explica al usuario qué se intentó y por qué no funcionó. NO oculta el fallo.

### Ubicación en el código

- `apps/agent-runtime/graph/nodes/run-tests.ts` — corre tests y reporta.
- `apps/agent-runtime/graph/nodes/self-heal.ts` — analiza fallo y propone corrección.
- `apps/agent-runtime/graph/edges/self-heal-loop.ts` — edge condicional que decide si reintentar.

### Contratos

**Input al nodo self-heal:**
```typescript
{
  ticket_run_id: string;
  cycle_number: 1 | 2 | 3;
  test_output: string;          // stdout + stderr del test runner
  current_code_changes: FileChange[];
  original_ticket: string;
}
```

**Output:**
```typescript
{
  decision: "retry_with_fix" | "abandon_and_report";
  fix_proposal?: FileChange[];
  reasoning: string;            // se persiste para audit
}
```

### Pasos de la pipeline

1. Capturar output del test runner (Vitest, Jest, etc. — detectado por discovery).
2. Si falla:
   a. Pasar al LLM: ticket original + cambios actuales + output del test + número de ciclo.
   b. LLM produce diagnóstico + fix propuesto.
   c. Aplicar fix en branch.
   d. Correr tests de nuevo.
3. Repetir hasta éxito o ciclo 3.
4. Si ciclo 3 falla: abrir PR con etiqueta `kala:tests-failing` + comentario explicando qué se intentó.

### Criterios de aceptación

- Reduce % de PRs con tests fallidos en >50% comparado con baseline sin self-healing.
- Tiempo total de los 3 ciclos no excede 5 minutos.
- Cada ciclo se persiste en `ticket_run_steps` para auditabilidad.
- Hard cap de 3 ciclos enforced en código (no configurable a más sin discusión).

### Notas de implementación

- **Kill switch:** una variable de entorno `SELF_HEAL_DISABLED=true` debe deshabilitar la capacidad sin redeploys, por si entra en loop infinito en producción.
- **Costo:** cada ciclo de self-heal cuesta tokens. Loguear costo acumulado y respetar el budget del tier.
- **Diagnóstico vacío:** si el LLM no logra diagnosticar (output ambiguo), no reintentar — abandonar y reportar.

---

## Capacidad 3 — Preview visual antes del PR (M2)

### Qué es

Para cualquier cambio que afecte UI, Kala genera screenshots before/after automáticamente y los adjunta al PR como comentarios. Soporta light/dark mode si el repo lo tiene, y al menos 2 breakpoints (mobile + desktop).

Resuelve el problema de "cliente final no entiende código" sin pedirle que lo entienda.

### Ubicación en el código

- `apps/preview-engine/` — servicio Playwright dockerizado.
- `apps/agent-runtime/graph/nodes/preview.ts` — nodo que decide si renderizar y orquesta el render.
- Storage de screenshots: S3 bucket por workspace.

### Contratos

**Input al preview engine:**
```typescript
{
  workspace_id: string;
  branch_before: string;
  branch_after: string;
  components_to_render: string[];   // paths relativos al repo
  config?: {
    breakpoints?: { width: number; height: number }[];  // default: [375x667, 1440x900]
    color_modes?: ("light" | "dark")[];                 // default: detectado
  }
}
```

**Output:**
```typescript
{
  renders: Array<{
    component: string;
    breakpoint: { width: number; height: number };
    color_mode: "light" | "dark";
    before_url: string;
    after_url: string;
    diff_url: string;       // imagen del diff visual
  }>;
  failures: Array<{
    component: string;
    reason: string;
  }>;
}
```

### Pasos de la pipeline

1. Determinar qué componentes afectó el cambio (parseando el diff de archivos).
2. Para cada componente:
   a. Construir el storybook/sandbox del componente en branch `before`.
   b. Renderizar con Playwright en cada combinación de breakpoint × color mode.
   c. Guardar PNG en S3.
   d. Repetir para branch `after`.
   e. Generar diff visual (pixelmatch o similar).
3. Adjuntar screenshots al PR vía comentario de GitHub/GitLab.

### Criterios de aceptación

- Funciona para componentes React con Next.js o Vite como bundler.
- Soporta light/dark mode si está configurado en el repo (detectado).
- Genera al menos 2 breakpoints (mobile + desktop).
- Timeout duro de 60s por render. Si excede, marca como `failed` y degrada (mostrar diff de código).
- Si el componente no se puede aislar (porque depende de estado global, API, etc.), degradar a screenshot de la página completa donde aparece.

### Degradación elegante (importante)

Si el preview engine falla por cualquier razón, el PR se abre igual con un comentario:

> *"Kala no pudo generar preview visual para este cambio. Razón: [...]. El diff de código está disponible para revisión manual."*

Nunca bloquear el PR por fallo de preview.

### Notas de implementación

- Aislamiento estricto: cada render corre en contenedor efímero, sin acceso a internet (salvo CDN de fuentes/imágenes públicas).
- No persistir el código del cliente fuera del contenedor.
- Limitar tamaño del repo clonado: si excede 500MB, abortar con explicación.

---

## Capacidad 4 — Multi-PR coordinado entre repositorios (M5)

### Qué es

Si un ticket toca frontend y backend que viven en repos separados, Kala genera dos PRs coordinados:

- Branch names alineados (ej: `feature/add-vat-field-frontend` y `feature/add-vat-field-backend`).
- Descripción cruzada en cada PR referenciando al otro.
- Quality gate verifica que ambos PRs pasen sus tests antes de marcar el ticket como "listo".
- Mergea (cuando los humanos aprueban) en orden correcto: backend primero, frontend después, salvo override.

### Ubicación en el código

- `apps/agent-runtime/multi-repo/` — lógica de planificación cross-repo.
- `apps/agent-runtime/graph/nodes/plan-multi-repo.ts` — nodo que decide si es multi-PR.
- Datos: `ticket_runs.is_multi_repo`, `pull_requests.linked_pr_ids`.

### Contratos

**Detección de multi-repo (en el nodo de planning):**

```typescript
{
  ticket: string;
  available_codebases: Array<{ id, name, type }>;  // type: "frontend" | "backend" | "fullstack" | "mobile"
}
```

**Output:**
```typescript
{
  is_multi_repo: boolean;
  plan: Array<{
    codebase_id: string;
    sub_task: string;          // qué cambios van en este repo
    depends_on: string[];      // IDs de otros sub-tasks
  }>;
}
```

### Pasos de la pipeline

1. Analizar el ticket → ¿el cambio toca múltiples capas?
2. Si sí, descomponer en sub-tareas por codebase.
3. Determinar dependencias (ej: el frontend depende del endpoint nuevo del backend).
4. Procesar sub-tareas en orden topológico.
5. Para cada sub-tarea, ejecutar el flujo normal (generar, self-heal, preview, abrir PR).
6. Cada PR recibe una descripción que referencia al otro: "Linked PR: org/repo#123".
7. Marcar el ticket como `multi_repo_pending` hasta que TODOS los PRs estén mergeados.

### Criterios de aceptación

- Funciona end-to-end para el caso "agregar campo en formulario que requiere endpoint nuevo".
- Probado en al menos 2 pilotos antes del cierre M5.
- Si un PR del par falla quality gate, el otro PR se marca con comentario alertando.
- El ticket no se cierra automáticamente — el dev senior debe aprobar el cierre tras revisar ambos PRs.

### Notas de implementación

- Multi-repo NO significa multi-PR cuando un solo repo es fullstack (Next.js fullstack). Detección debe distinguir.
- Si el plan es ambiguo (no claro si es multi o no), default es **single-repo** y se pregunta al usuario via comentario en el ticket.
- Limitación v1: máximo 2 repos coordinados. 3+ se difiere a v1.5.

---

## Capacidad 5 — Knowledge Base editable por cliente (M3 base, M4 completa)

### Qué es

Por cada cliente final de la agencia, hay un workspace con una UI dedicada que muestra y permite editar:

- Convenciones detectadas (auto + manual).
- Decisiones técnicas anteriores con justificación.
- Glosario del negocio del cliente.
- Changelog en lenguaje natural de todos los PRs mergeados.

Exportable a markdown. Genera **switching cost inverso**: el cliente final eventualmente le exige a la agencia que mantenga Kala porque la documentación viva está ahí.

### Ubicación en el código

- `apps/web/app/(dashboard)/workspaces/[id]/knowledge-base/` — UI.
- `apps/api/routes/knowledge-base.ts` — API.
- Tablas: `kb_entries`, `kb_revisions`.

### Contratos

**Entidad `kb_entries`:**
```typescript
{
  id: string;
  workspace_id: string;
  type: "convention" | "decision" | "glossary_term" | "changelog" | "summary";
  title: string;
  content: string;            // markdown
  auto_generated: boolean;
  source: string | null;      // si auto: "discovery" | "ticket_run:<id>" | etc.
  created_at: timestamp;
  last_edited_by: user_id | null;
  last_edited_at: timestamp | null;
}
```

**Operaciones expuestas:**
- `GET /v1/workspaces/:id/kb` — listar entradas con filtros por tipo.
- `GET /v1/workspaces/:id/kb/:entryId` — leer una entrada con su historial.
- `PUT /v1/workspaces/:id/kb/:entryId` — editar (crea revisión).
- `POST /v1/workspaces/:id/kb` — crear entrada manual.
- `DELETE /v1/workspaces/:id/kb/:entryId` — soft delete.
- `GET /v1/workspaces/:id/kb/export?format=markdown` — exportar todo.

### Definition of Done

**M3 (base):** UI read-only con todo lo auto-detectado por discovery. Vista organizada por tipo. Búsqueda básica.

**M4 (completa):**
- UI completa de edición (markdown editor in-place).
- Versionado: cada edición crea una revisión, historial visible.
- Marcado claro entre entradas auto vs manuales.
- Cuando una entrada auto es editada manualmente, futuras re-detecciones del discovery NO la sobrescriben — preservan la edición manual.
- Exportable a markdown como un solo archivo o un zip con archivos por tipo.

### Notas de implementación

- Edición concurrente: usar last-write-wins con alerta de conflicto. No vale la pena CRDT en v1.
- Cuando se mergea un PR, automáticamente generar entrada `changelog` con texto del PR. Esto alimenta el knowledge sin esfuerzo manual.
- La KB es READ-ONLY desde el agent-runtime — el agente la lee como contexto, pero nunca la modifica directamente. Las modificaciones automáticas son vía jobs separados (discovery, post-merge changelog).

---

## Capacidad 6 — Dashboard utilización facturable (M4 base, M6 completa)

### Qué es

Reporte mensual ejecutivo dirigido al **managing partner** (decisor económico):

- "Sin Kala, tu ratio facturable habría sido X%. Con Kala, fue Y%."
- "Eso equivale a USD Z de margen adicional este mes."
- "Tu top 3 clientes que más se benefician: Cliente A (340h liberadas), B, C."
- Comparativo mes a mes.
- Trend de adopción interna por dev.

**Esto acelera 3x el cierre comercial** y justifica el pricing premium. Es la capacidad MÁS importante para el negocio, aunque sea la última en construirse.

### Ubicación en el código

- `apps/web/app/(dashboard)/managing-partner/` — UI.
- `packages/audit/metrics.ts` — cálculo de métricas.
- Tablas: `billable_utilization_events`, `monthly_workspace_summaries`.

### Contratos

**Eventos que alimentan métricas:**

Cada uno de estos eventos se persiste en `billable_utilization_events` con `event_type` y payload:

- `pr_generated` — agente abrió un PR.
- `pr_accepted_unmodified` — PR mergeado sin commits adicionales > 20 líneas.
- `pr_accepted_modified` — PR mergeado con commits adicionales pero <100 líneas modificadas.
- `pr_rejected` — PR cerrado sin merge.
- `manual_hours_saved` — estimación de horas equivalentes ahorradas (cálculo basado en complejidad del ticket).

**Agregación mensual:**

Job nocturno que computa por workspace:
```typescript
{
  workspace_id: string;
  month: "2026-05";
  prs_generated: number;
  prs_accepted_unmodified: number;
  prs_accepted_modified: number;
  prs_rejected: number;
  estimated_hours_saved: number;
  estimated_revenue_added_usd: number;   // hours_saved * billable_rate
  billable_rate_used_usd: number;        // configurable por workspace, default $50
  acceptance_rate_pct: number;
}
```

### Definition of Done

**M4 (base):**
- UI con métricas actuales del mes en curso.
- Lista de PRs procesados con estado.
- Filtro por workspace.

**M6 (completa):**
- Reporte ejecutivo mensual auto-generado el día 1 de cada mes.
- Exportable a PDF (uso de Capacidad 3 / Playwright para render) y CSV.
- Comparativo mes-a-mes con trend visual.
- Top 3 clientes que más se benefician.
- Trend de adopción por dev (cuántos PRs revisó/aprobó cada dev).
- **Texto narrativo auto-generado** (LLM) tipo: "Este mes Kala procesó 230 tickets para 8 de tus clientes, ahorrando aproximadamente 470 horas equivalentes a USD 23,500 de revenue adicional. Tu cliente Cliente-X-de-tu-agencia fue el de mayor adopción con 89 tickets procesados."
- Configuración del `billable_rate_used_usd` por workspace.

### Notas de implementación

- **Honestidad de las métricas:** el `estimated_hours_saved` debe ser conservador. Mejor subestimar y sorprender que sobreestimar y perder credibilidad.
- Fórmula sugerida v1: `hours_saved = 0.5h base por PR Tipo A aceptado + 1.5h base por PR Tipo B aceptado`. Validar con clientes piloto y ajustar.
- **No prometer ROI específico en marketing.** En el dashboard sí, porque está basado en datos reales del cliente.
- **Cuidado con la privacidad cross-tenant en agregaciones.** Una agencia ve solo sus métricas, jamás las de otra agencia. Test E2E obligatorio.

---

## Cómo se compone todo

Una mirada al flujo completo cuando todas las capacidades están operando:

1. Agencia conecta repo de Cliente-A → **Capacidad 1** corre discovery.
2. Discovery puebla `kb_entries` y `codebase_conventions` → **Capacidad 5** los muestra read-only.
3. Dev senior de agencia edita una convención en KB → **Capacidad 5** la marca como `manual`.
4. Usuario crea ticket Tipo A sobre Cliente-A → agente procesa usando KB como contexto.
5. Agente genera código → corre tests → falla → **Capacidad 2** se activa → 2 ciclos después, tests pasan.
6. Cambio afecta UI → **Capacidad 3** renderiza screenshots before/after.
7. Cambio toca también backend en repo separado → **Capacidad 4** crea 2 PRs coordinados.
8. PRs se abren con preview adjunto, descripción cruzada, comentario inicial del agente.
9. Dev senior revisa → mergea ambos PRs.
10. Sistema genera `changelog` automático en KB → **Capacidad 5** lo persiste.
11. Eventos `pr_accepted_unmodified` × 2 se persisten → **Capacidad 6** los suma al mes.
12. Día 1 del siguiente mes, el managing partner abre el dashboard → ve el ROI del mes.

Cada capacidad es independiente pero las 6 juntas componen el moat real.
