---
name: harness-audit
description: Cuando el usuario quiere auditar el harness completo del proyecto para detectar drift, inconsistencias, deuda técnica y desviaciones vs best practices de Anthropic. Triggers - "audita el harness", "revisá inconsistencias", "limpiá drift", "qué hay para limpiar", al cerrar un bloque de fases. Primera corrida descubre la estructura del proyecto y guarda PROJECT_PROFILE.md. Produce HARNESS_AUDIT_<fecha>.md con secciones A (Claude Code harness), B (subsistema principal), C (compartido/docs), D (best practices vs canon Anthropic).
user-invocable: true
allowed-tools:
  - Read
  - Glob
  - Grep
  - Bash
  - Write
  - Edit
  - WebFetch
model: claude-sonnet-4-6
effort: high
context: fork
---

# Skill: Harness Audit

Audita un proyecto desde **4 lentes** y produce un reporte accionable. Es agnóstico — la primera corrida descubre la estructura del proyecto y la persiste en `PROJECT_PROFILE.md`; las siguientes corren contra ese perfil.

## Las 4 lentes

1. **Consistencia interna** — entidades que se contradicen entre sí (settings vs settings.local, frontmatters rotos, hooks referenciados sin script).
2. **Drift con la realidad** — referencias a cosas que cambiaron, se borraron o nunca existieron (docs vs código, validators vs schema, ROADMAP vs STATUS).
3. **Higiene operacional** — limpieza no semántica (rotación de logs, archivos `.bak`, dirs legacy, memorias viejas).
4. **Best practices vs canon Anthropic** — el harness se compara contra `BEST_PRACTICES.md` (snapshot oficial). Es la lente que detecta calidad de diseño, no solo consistencia.

## Estructura del template

Este skill espera 3 archivos al lado del `SKILL.md`:

- `BEST_PRACTICES.md` — snapshot curado de fuentes Anthropic. Lo lee Auditor D.
- `PROJECT_PROFILE.md` — perfil del proyecto destino. Lo genera Fase 0 si no existe; lo leen todos los auditores.
- `PROJECT_PROFILE.md.example` — referencia de qué campos lleva el perfil (no se modifica).

## Modos del skill

El skill detecta su modo automáticamente al arrancar:

- **Modo bootstrap** — no existe `./PROJECT_PROFILE.md` (al lado del SKILL.md). Corre Fase 0 → genera perfil → muestra resumen → ofrece arrancar audit completo.
- **Modo audit (default)** — `PROJECT_PROFILE.md` existe, no hay reporte activo en raíz. Corre Fase 1 → 4.
- **Modo apply** — hay `HARNESS_AUDIT_<fecha>.md` con tareas `- [ ]` Y el usuario dice "dale", "avanzá", "aplicá". Corre Fase 5.
- **Modo refresh-bp** — el usuario dice "refrescá el best practices del harness-audit". Corre Fase 6 (re-fetch de fuentes canon).

Si hay ambigüedad, preguntar antes de arrancar.

## Proceso

### Fase 0 — Discovery (solo en bootstrap)

Objetivo: generar un `PROJECT_PROFILE.md` razonable sin pedir al usuario datos que el codebase ya tiene.

1. **Escanear estructura básica con Glob/Read**:
   - `package.json`, `pyproject.toml`, `Cargo.toml`, `go.mod`, `requirements.txt` → detectar stack.
   - `CLAUDE.md` raíz → leer si existe; extraer mentions de stack/módulos/comandos.
   - `README.md` raíz → descripción del proyecto.
   - `ROADMAP.md`, `PROJECT_STATUS.md`, `CHANGELOG.md`, `TODO.md`, `STATUS.md` → marcar cuáles existen.
   - `docs/`, `content/docs/`, `documentation/` → carpeta de docs.
   - `src/`, `app/`, `lib/`, `pages/`, `api/`, `services/` → estructura general.
   - `.claude/` → inventariar skills, agents, hooks, settings existentes.

2. **Detectar memorias Claude**: probar `~/.claude/projects/-<sanitized-cwd>/memory/`. Si existe, listar archivos `.md`. Si no, marcar `n/a`.

3. **Inferir el "subsistema principal" (Auditor B)** por presencia de carpetas:
   - `src/lib/agent/`, `src/agents/`, `agents/` → sistema con agente embebido
   - `src/app/api/`, `pages/api/`, `routes/`, `app/api/` → backend API
   - `src/jobs/`, `workers/`, `cron/`, `vercel.json` con `crons` → procesos programados
   - `services/`, `src/services/` con muchas integraciones → orquestador de servicios externos
   - Nada de lo anterior → marcar perfil con `Auditor B = none` (la sección se omite del reporte)

4. **Detectar mapeos doc↔código**: si hay carpeta de docs, listar subcarpetas y heurísticamente mapearlas a carpetas en `src/`/`app/` por nombre (ej: `docs/api/` ↔ `src/app/api/`, `docs/auth/` ↔ `src/lib/auth.ts` + `src/middleware.ts`).

5. **Escribir `PROJECT_PROFILE.md`** (al lado del SKILL.md, no en la raíz del repo) con los valores detectados.

6. **Mostrar al usuario un resumen del perfil** (8-12 bullets) y preguntar vía AskUserQuestion si quiere ajustar algo o arrancar el audit directo.

7. Si dice "dale" → arrancar Fase 1. Si pide ajustes → AskUserQuestion sobre los campos ambiguos, update del perfil, después Fase 1.

### Fase 1 — Recolección (paralela, silenciosa)

**Antes de arrancar**: leer los últimos 2-3 reportes en `.claude/audits/` si existen. Esto da contexto sobre qué se ignoró antes (decisiones del usuario) y qué drift es recurrente. No "aplicar reglas persistentes" — solo razonar sobre la historia.

Spawn **4 sub-agents Explore en paralelo** (un solo mensaje, 4 tool calls). Cada uno recibe `PROJECT_PROFILE.md` y `BEST_PRACTICES.md` como contexto.

**Auditor A — Claude Code harness**
Scope: `.claude/skills/`, `.claude/agents/`, `.claude/hooks/`, `.claude/logs/`, `.claude/rules/`, `.claude/templates/`, `.claude/settings.json`, `.claude/settings.local.json`, dirs legacy si el perfil los lista, memorias en el path del perfil, `CLAUDE.md` raíz.
Detectores: ver sección "Catálogo de detectores — Auditor A" abajo.
Output: hallazgos estructurados (path:línea + descripción + severidad crítico/importante/menor).

**Auditor B — Subsistema principal del proyecto** (omitir si perfil dice `none`)
Scope: las rutas declaradas en el perfil bajo "Capas del sistema".
Detectores: ver "Catálogo — Auditor B" abajo. El conjunto exacto depende de qué declare el perfil (hay tabla de "detector → requiere campo del perfil").
Output: ídem.

**Auditor C — Compartido / Docs / Fuentes de verdad**
Scope: la carpeta de docs declarada en el perfil, ROADMAP/STATUS si existen, scripts huérfanos en paths declarados, `.env.example`, búsqueda de `.bak`/`.old`/`_v2`/`temp_` en `src/` (excluir `node_modules`, `.next`, `dist`).
Detectores: ver "Catálogo — Auditor C". Cada mapeo doc↔código del perfil genera un detector específico de drift.
Output: ídem.

**Auditor D — Best practices vs canon Anthropic** (NUEVO, siempre corre si hay `.claude/`)
Scope: el harness completo (skills, agents, hooks, settings, memorias, CLAUDE.md). Compara contra principios y anti-patterns de `BEST_PRACTICES.md`.
Detectores: ver "Catálogo — Auditor D" abajo. Cada finding **debe citar la sección de `BEST_PRACTICES.md` que viola** (`§1`, `§2`, `§3`, `§4`). Si no se puede citar, no se reporta como D — va a A/B/C si aplica como drift.
Output: ídem, con campo extra `viola: §X`.

### Fase 2 — Clarificación (AskUserQuestion)

Tras consolidar los 4 reportes, para cada hallazgo ambiguo donde la decisión no es obvia, hacer **máximo 4 preguntas** con AskUserQuestion. Reglas:

- Agrupar similares con `multiSelect: true`.
- No preguntar lo obvio: rotar logs >200KB, corregir typos en frontmatters, archivar reportes viejos.
- Si el usuario ya respondió algo en la sesión actual ("borrá todo lo legacy", "consolidá memorias"), aplicar el criterio sin re-preguntar.
- Preguntas típicas: consolidación de memorias solapadas, borrado vs archivado de skills sin uso, mantener vs limpiar referencias legacy en `.env.example`, qué hacer con findings de D que requieren refactor (escalar a agent `architect`).

### Fase 3 — Generación del reporte

Escribir `HARNESS_AUDIT_<YYYY-MM-DD>.md` en la **raíz del repo del proyecto destino** con esta estructura exacta:

```markdown
# Harness Audit — <YYYY-MM-DD>

## TL;DR
- N drifts críticos · N importantes · N menores
- N desviaciones vs best practices (Sección D)
- Top 3 acciones recomendadas:
  1. ...
  2. ...
  3. ...

## Sección A — Harness de Claude Code (.claude/)

### A.1 Consistencia interna
- **[crítico]** [path:línea] descripción → acción concreta (comando o edit)
- **[importante]** ...
- **[menor]** ...

### A.2 Drift con la realidad
...

### A.3 Higiene operacional
...

## Sección B — <Subsistema principal del proyecto>

> Si el perfil declaró `Auditor B = none`, escribir `_No aplica en este proyecto._` y omitir B.1/B.2/B.3.

### B.1 Consistencia interna
### B.2 Drift con la realidad
### B.3 Higiene operacional

## Sección C — Compartido (docs y fuentes de verdad)

### C.1 Consistencia interna
### C.2 Drift con la realidad
### C.3 Higiene operacional

## Sección D — Best practices vs canon Anthropic

> Cada finding cita §1/§2/§3/§4 de BEST_PRACTICES.md. Si no cita, no es D.

### D.1 Context engineering + skill design (§1)
- **[importante]** [path] descripción → acción → viola §1 (Context Engineering)

### D.2 Agent / subagent design (§2)
...

### D.3 Hooks + permissions + DoD enforcement (§3)
...

### D.4 Feedback loops + observabilidad (§4)
...

## Plan de aplicación

Orden sugerido con dependencias. Cross-sección si aplica.

- [ ] **A1** — descripción · archivos · comando (si aplica)
- [ ] **A2** — ...
- [ ] **B1** — ...
- [ ] **C1** — ...
- [ ] **D1** — ... (acciones de Sección D suelen ser refactors; si >300 LOC, marcar "escalation: agent architect")

## Decisiones pendientes

Cosas que requieren input humano antes de aplicar (si quedaron tras Fase 2).

- ...
```

Si una subsección no tiene hallazgos, escribir `_Sin drift detectado._` (o `_Sin desviaciones detectadas vs §X._` en D). No eliminar la subsección — mantiene formato estable entre corridas para diff-friendly review.

### Fase 4 — Sugerir avanzar

Mensaje final al usuario:

> Reporte generado en `HARNESS_AUDIT_<fecha>.md`. **A: N · B: M · C: K · D: L** acciones.
> ¿Avanzamos con la implementación? Puedo arrancar por <top priority concreta del plan>.

Si el reporte termina con 0 acciones aplicables, decir literalmente: "Sistema limpio, sin drift accionable detectado." No inventar trabajo.

### Fase 5 — Modo apply

Si el usuario dice "dale", "avanzá", "aplicá":

1. Leer el `HARNESS_AUDIT_<fecha>.md` más reciente en la raíz.
2. Extraer las tareas `- [ ]` del "Plan de aplicación" en orden.
3. Ejecutar cada una. Para cambios destructivos (drop tabla, borrar archivos, `rm -rf`, modificar settings.json), pedir confirmación antes.
4. Marcar `- [x]` en el reporte tras cada acción exitosa.
5. Al terminar:
   - Crear `.claude/audits/` si no existe.
   - Mover el reporte completado a `.claude/audits/HARNESS_AUDIT_<fecha>.md`.
   - Reportar resumen: "N acciones aplicadas, M skipped (causa)".

Si una acción falla, **no continuar con las siguientes** — reportar el error y preguntar cómo proceder.

### Fase 6 — Refresh de best practices

Si el usuario dice "refrescá el best practices del harness-audit":

1. Leer la sección "Fuentes" de `BEST_PRACTICES.md` actual.
2. Hacer WebFetch a cada URL (en paralelo si son ≤3).
3. Comparar contenido con la versión actual del documento. Identificar:
   - Principios nuevos no cubiertos
   - Anti-patterns nuevos
   - Cambios de terminología (ej: "Task tool" → "Agent tool" en v2.1.63)
4. Re-escribir `BEST_PRACTICES.md` actualizando "Última actualización: <hoy>" y agregando lo nuevo. Mantener la estructura de 4 secciones + detectores derivados.
5. Reportar al usuario en una línea: "Best practices refrescado. N principios nuevos, M anti-patterns nuevos. Ver diff con `git diff BEST_PRACTICES.md`."

---

## Catálogo de detectores

### Auditor A — Claude Code harness

- `check_memory_overlap` — agrupar memorias por palabras clave compartidas en `description:`. Reportar grupos ≥2.
- `check_memory_age` — memorias con mtime >90 días sin update.
- `check_phantom_refs_in_claudemd` — mentions de skills/agents/utilidades en `CLAUDE.md` por nombre. Para cada match, verificar que el archivo correspondiente exista.
- `check_skill_frontmatter` — cada `SKILL.md` tiene `name`, `description`, `allowed-tools`, `model`. `description:` con verbos de trigger (sino → finding de D, no de A).
- `check_agent_frontmatter` — cada agente cumple template (`name`, `description`, `tools`, `model`).
- `check_settings_consistency` — comparar keys/permisos en `settings.json` vs `settings.local.json` por contradicciones.
- `check_hook_scripts_exist` — cada hook script referenciado en `settings.json` existe en `.claude/hooks/` y es ejecutable (`chmod +x`).
- `check_legacy_dirs` — existencia de dirs legacy declarados en el perfil con contenido (`.agents/`, `.source/`, etc.).
- `check_log_rotation` — `.claude/logs/session.log` >200KB; ausencia de archivo de compact-summary si la convención lo declara.

### Auditor B — Subsistema principal (condicionales según perfil)

> Si el perfil dice `Auditor B = none`, omitir esta sección entera.

- `check_module_frontmatter` — si el subsistema usa archivos con frontmatter (skills internos, prompts, etc.), validar campos requeridos.
- `check_handler_registry` — si el perfil declara registry de tools/handlers/jobs, verificar que cada handler exportado existe en disco y viceversa.
- `check_schema_validators_drift` — si el perfil declara validators (Zod, Pydantic, etc.) acoplados a schema DB, comparar campos.
- `check_cron_handlers_exist` — si el perfil declara fuente de crons (vercel.json, crontab, scheduled jobs), validar que cada cron resuelve a un handler real.
- `check_event_handlers_complete` — si el perfil declara enum de eventos, validar handlers vs values.
- `check_outputFileTracing_paths` — Next.js: paths en `next.config.ts` (`outputFileTracingIncludes`) existen en disco.
- `check_test_coverage_gaps` — si el perfil declara carpeta de tests, fases ✅ del ROADMAP que tocaron el subsistema sin spec correspondiente.

### Auditor C — Compartido / Docs (condicionales según perfil)

> Si el perfil no declara carpeta de docs, omitir los detectores `check_docs_*`.

- `check_docs_*_drift` — un detector por cada mapeo doc↔código declarado en el perfil. Comparar tablas/columnas/endpoints/skills/eventos documentados vs código real.
- `check_docs_freshness` — `.mdx`/`.md` con mtime previo al último cambio relevante en el código que documenta.
- `check_docs_internal_refs` — links `[texto](/docs/...)` o `[texto](../...)` resuelven a archivos existentes.
- `check_docs_code_snippets` — bloques de código que referencian rutas/símbolos (`src/lib/...`, imports) resuelven a código real.
- `check_docs_phase_coverage` — fases ✅ del ROADMAP sin doc que las mencione (heurística: número de fase + keywords del título + nombres de features/tablas tocadas).
- `check_roadmap_vs_status` — gap entre mtime de ROADMAP vs fecha declarada en STATUS >7 días.
- `check_status_vs_code` — STATUS enumera módulos operativos. Validar que código presente y módulos listados coinciden.
- `check_orphan_scripts` — archivos en carpetas de scripts declaradas en el perfil con mtime >60 días y sin imports activos (grep nombre como import).
- `check_env_example_drift` — vars en `.env.example` no usadas en código (grep `process.env.VAR_NAME` o equivalente).
- `check_bak_files` — `.bak`, `.old`, `_v2`, `_old`, `temp_` en paths del proyecto (excluir `node_modules`, `.next`, `dist`, `build`).
- `check_deprecated_marks` — comentarios "deprecated"/"DEPRECATED" en código vs uso real.

**Spec-kit (solo si el proyecto adoptó spec-kit — detectar por presencia de `specs/` o `.specify/memory/constitution.md`):**

- `check_speckit_spec_freshness` — sub-dirs en `specs/NNN-<slug>/` con mtime >30 días Y tasks `- [ ]` abiertas en `tasks.md`. Severidad **importante**.
- `check_speckit_constitution_drift` — `.specify/memory/constitution.md` (Core Principles + Technology Constraints + Workflow Gates) vs guidance del proyecto (CLAUDE.md, rules, memorias de feedback). Reglas contradictorias → **crítico**. La constitución trumpa; el fix va a la guidance, salvo amendment con bump de versión.
- `check_speckit_roadmap_consistency` — specs con todas las tasks `- [x]` sin entry en ROADMAP/STATUS referenciando `specs/NNN-<slug>` → drift **importante** (loop sin cerrar). Inversamente: entries que mencionan specs inexistentes → **menor**.
- `check_speckit_upstream_freshness` — leer SHA en `.claude/templates/speckit/README.md`. Si el commit upstream `main` actual (gh api) es >90 días más nuevo que el SHA local → drift **menor** (refresh recomendado).
- `check_speckit_orphan_scripts` — presencia de `.specify/scripts/bash/` o `.specify/scripts/powershell/` (no aplica si el proyecto adoptó spec-kit manualmente sin el CLI `specify`) → drift **menor** (limpieza).

### Auditor D — Best practices vs canon Anthropic (siempre corre)

> Cada detector cita la sección de `BEST_PRACTICES.md` que aplica. Findings sin cita no se reportan.

**§1 — Context engineering + skill design:**
- `check_claudemd_size` (§1) — peso de CLAUDE.md >10KB o >250 líneas amerita revisión. Reportar % de contenido condicional.
- `check_claudemd_self_evident` (§1) — líneas que enuncian prácticas auto-evidentes ("escribí código limpio", "usá nombres descriptivos").
- `check_skill_trigger_quality` (§1) — `description:` de skills sin verbos de trigger ("cuando", "al", "antes de").
- `check_skill_overlap` (§1) — skills con `description:` semánticamente solapadas (mismos verbos + mismo dominio).
- `check_skill_frontmatter_complete` (§1) — falta `name` o `description`. Skill no carga.
- `check_progressive_disclosure` (§1) — `SKILL.md` >800 líneas sin archivos auxiliares.

**§2 — Agent / subagent design:**
- `check_agent_tool_budget` (§2) — agentes con `tools: *` o lista excesiva sin justificación en el system prompt.
- `check_agent_model_assignment` (§2) — Opus en validación liviana, Haiku en arquitectura.
- `check_agent_description_specificity` (§2) — `description:` ambigua ("for various tasks") en agentes custom.
- `check_subagent_usage_gap` (§2) — skills con triggers de "investigar/explorar/auditar" sin instrucción de spawning subagent.
- `check_agent_redundancy` (§2) — múltiples agentes con responsabilidades solapadas.

**§3 — Hooks + permissions + DoD enforcement:**
- `check_permission_breadth` (§3) — entries `Bash` o `Bash(*)` sin patrón restrictivo.
- `check_hook_dod_coverage` (§3) — DoD items en CLAUDE.md sin hook que los enforce.
- `check_hook_scripts_match_settings` (§3) — scripts referenciados existen y son ejecutables.
- `check_settings_contradictions` (§3) — keys con valores divergentes entre settings.json y settings.local.json.
- `check_bypass_permissions_usage` (§3) — uso de `bypassPermissions` sin justificación explícita.
- `check_silent_hook_failures` (§3) — scripts de hooks con `2>/dev/null` o redirección que descarta errores.

**§4 — Feedback loops + observabilidad:**
- `check_silent_catches` (§4) — patrones `catch.*{}`, `catch.*pass`, `except:\s*pass` en código del proyecto.
- `check_log_structure` (§4) — handlers de API con `catch` sin logging estructurado por scope.
- `check_feedback_memory_staleness` (§4) — memorias de feedback con mtime >180 días y referencias a archivos/funciones que ya no existen.
- `check_postmortem_capture` (§4) — errores recurrentes en audits previos sin memoria/skill nueva después.
- `check_verification_hooks` (§4) — features críticas (auth, DB, externos) sin hook de smoke test o test E2E.
- `check_audit_archive_health` (§4) — `.claude/audits/` con reportes inconsistentes (formatos mezclados, fechas mal puestas).

---

## Reglas operativas

- **Siempre** correr los 4 auditores en paralelo en Fase 1, no secuencial.
- **Nunca** aplicar fixes en modo audit — solo reportar.
- **Nunca** pedir confirmación para cambios no destructivos en modo apply (edits a markdown, agregar entries en frontmatter). Sí pedirla para destructivos (borrar archivos, drop tabla, modificar settings.json).
- **Si** un finding de D sugiere refactor >300 LOC, marcarlo como "escalation: agent `architect`" en lugar de incluirlo en el plan de aplicación con `- [ ]`.
- **Si** el reporte termina con 0 acciones, decir "Sistema limpio, sin drift accionable detectado" en Fase 4.
- **Honrar la separación** A/B/C/D — no mezclar conceptos. Si un finding aplica a varias, ponerlo donde tiene la severidad más alta y cross-referenciarlo.
- **Severidades:**
  - **crítico**: rompe funcionalidad o seguridad (handler de cron faltante, validator divergente del schema, env var expuesta, doc que miente sobre el modelo de datos, silent catch en handler de producción, `bypassPermissions` sin justificación).
  - **importante**: causa confusión o trabajo manual repetido (STATUS desactualizado, memorias solapadas, doc desactualizada, links internos rotos, CLAUDE.md inflado, skills con triggers ambiguos, agents con tools=`*`).
  - **menor**: limpieza (logs sin rotar, `.bak` files, dirs legacy vacíos, typos en docs, memoria muy vieja sin impacto activo).
- **Docs son espejo del sistema.** Drift entre `docs/` y código va como mínimo a "importante" en C, y a "crítico" si toca modelo de datos, auth, reglas de negocio o subsistema principal.
- **D no reemplaza A/B/C.** A/B/C detectan drift contra la realidad del proyecto; D detecta calidad del diseño contra canon. Un mismo síntoma puede aparecer en ambos (ej: skill sin frontmatter completo → A.1 por "no carga" + D.1 por "viola §1").

## Formato de salida

Dos outputs:

1. **Archivo `HARNESS_AUDIT_<YYYY-MM-DD>.md`** en la raíz del repo (formato en Fase 3).
2. **Mensaje en la conversación** al final de Fase 4 (formato en Fase 4).

En modo apply: el archivo con `- [x]` marcados, luego movido a `.claude/audits/` + mensaje con resumen.

En modo refresh-bp: `BEST_PRACTICES.md` actualizado + mensaje resumen.

## Ejemplo de uso

```
Trigger: "auditá el harness antes de cerrar la fase 12"
Si es primera vez en este proyecto: corre Fase 0 → genera PROJECT_PROFILE.md
                                    → muestra resumen → "¿arrancamos?" → Fase 1.
Si ya hay perfil: salta a Fase 1.
Output: HARNESS_AUDIT_<fecha>.md en raíz con A/B/C/D
        + mensaje proponiendo arrancar por la acción top priority.

Trigger: "dale, aplicá lo del audit"
Output: ejecución de tareas, reporte movido a .claude/audits/
        + resumen "N aplicadas, M skipped".

Trigger: "refrescá el best practices del harness-audit"
Output: BEST_PRACTICES.md actualizado con WebFetch a fuentes canon
        + resumen "N principios nuevos, M anti-patterns nuevos".
```
