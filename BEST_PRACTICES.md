# Best Practices — Agent Harness Design

> Snapshot curado de fuentes oficiales de Anthropic.
> Última actualización: 2026-05-18
> Refrescar cuando aparezcan posts/docs nuevos: decir "refrescá el best practices del harness-audit" → el skill re-corre WebFetch sobre las URLs canon.

Este documento es la referencia de Anthropic para diseñar un agent harness sano. Cada principio incluye anti-patterns y detectores derivados que `harness-audit` usa en la Sección D del reporte.

---

## 1. Context Engineering + Skill Design

### Principios

**El context window es el recurso más escaso.** "LLM performance degrades as context fills." Cada archivo leído, cada output de comando, cada mensaje del historial pesa. Tratar al contexto como código: revisar cuando algo va mal, podar regularmente, observar si los cambios efectivamente cambian el comportamiento.

**CLAUDE.md mínimo y curado.** "Bloated CLAUDE.md files cause Claude to ignore your actual instructions!" Para cada línea preguntarse: *"Would removing this cause Claude to make mistakes?"* Si la respuesta es no, cortar. Lo que aplica siempre va a CLAUDE.md; lo condicional o por dominio va a skills.

**Qué incluir en CLAUDE.md:**
- Comandos Bash que Claude no puede adivinar
- Reglas de estilo que difieren del default
- Instrucciones de testing y test runners preferidos
- Etiqueta del repo (branch naming, PR conventions)
- Decisiones arquitectónicas específicas del proyecto
- Quirks del entorno de desarrollo (env vars requeridas)
- Gotchas o comportamientos no obvios

**Qué excluir de CLAUDE.md:**
- Cualquier cosa que Claude pueda inferir leyendo el código
- Convenciones estándar del lenguaje
- Documentación detallada de API (linkear en su lugar)
- Información que cambia frecuentemente
- Explicaciones largas o tutoriales
- Descripciones archivo-por-archivo del codebase
- Prácticas auto-evidentes ("escribí código limpio")

**Skills para conocimiento por demanda.** "CLAUDE.md is loaded every session, so only include things that apply broadly. For domain knowledge or workflows that are only relevant sometimes, use skills instead. Claude loads them on demand without bloating every conversation."

**Frontmatter completo en skills:**
```yaml
---
name: <slug>
description: <cuándo activarse — verbos de trigger, no descripción genérica>
---
```

Skills pueden incluir `disable-model-invocation: true` para workflows con side effects que se invocan manualmente (`/skill-name`).

**Progressive disclosure.** Si un skill crece mucho, partirlo en archivos auxiliares que el LLM lee bajo demanda (no inyectar todo al frente).

**Triggers claros.** El `description:` del skill debe decir **cuándo activarse**, no qué hace. Verbos de trigger: "cuando el usuario...", "antes de cerrar...", "al detectar...". Sin triggers explícitos, Claude no delega.

### Anti-patterns

- CLAUDE.md >10KB con detalles que rara vez se necesitan
- Skills sin frontmatter completo o con `description:` ambigua ("for various tasks")
- Múltiples skills cubriendo el mismo dominio sin separación clara
- Skills monolíticos >800 líneas sin progressive disclosure
- Reglas que Claude ya cumple sin la instrucción (deletear o mover a hook)
- Si Claude pregunta cosas que ya están en CLAUDE.md, el archivo es demasiado largo

### Detectores derivados (Auditor D)

- `check_claudemd_size` — peso de `CLAUDE.md` y % de contenido condicional que podría migrarse a skills. Threshold: >10KB o >250 líneas amerita revisión.
- `check_claudemd_self_evident` — líneas que enuncian prácticas auto-evidentes ("escribí código limpio", "usá nombres descriptivos"). Reportar para podar.
- `check_skill_trigger_quality` — `description:` de skills sin verbos de trigger ("cuando", "al", "antes de", "después de"). Skill no se auto-activa.
- `check_skill_overlap` — skills con `description:` semánticamente solapadas (mismos verbos + mismo dominio). Riesgo de no-determinismo de cuál se invoca.
- `check_skill_frontmatter_complete` — falta `name` o `description`. Skill no carga.
- `check_progressive_disclosure` — `SKILL.md` >800 líneas sin archivos auxiliares. Candidato a partir.

---

## 2. Agent / Subagent Design

### Principios

**Subagents para tareas con contexto desechable.** "Use a subagent when a side task would flood your main conversation with search results, logs, or file contents you won't reference again: the subagent does that work in its own context and returns only the summary."

**Beneficios canónicos:**
- Preservar contexto (exploración fuera del main thread)
- Enforzar constraints (limitar tools por subagent)
- Reusar configuraciones (user-level subagents cross-project)
- Especializar comportamiento (system prompt focalizado)
- Controlar costos (rutear a Haiku para tareas livianas)

**Cuándo subagent vs main conversation:**

| Main conversation | Subagent |
| --- | --- |
| Iteración con back-and-forth | Output verboso que no necesitás después |
| Fases comparten contexto (plan → impl → test) | Constraints de tools o permisos |
| Cambio quick y targeted | Trabajo self-contained que devuelve summary |
| Latencia importa | (subagents arrancan fresh, agregan latencia) |

**Subagents vs Skills.** "Consider Skills instead when you want reusable prompts or workflows that run in the main conversation context rather than isolated subagent context." Subagent = contexto separado + tools restringidas + modelo posiblemente distinto. Skill = inyección en contexto actual.

**Tool budget minimal.** "Design focused subagents: each subagent should excel at one specific task. Limit tool access: grant only necessary permissions for security and focus." Sin `tools: *` salvo justificación explícita.

**Modelos por capacidad.**
- **Haiku**: lookups, validación liviana, exploración rápida (default del built-in `Explore`)
- **Sonnet**: implementación, code review, análisis estándar
- **Opus**: decisiones de arquitectura hard-to-revert, refactors estructurales con impacto multi-módulo

Subagent `model: inherit` es default — usarlo cuando no hay razón fuerte para fijar.

**Patrones de Building Effective Agents:**
- **Prompt chaining**: subtareas fijas en secuencia. Trade-off: latencia vs precisión.
- **Routing**: clasificador que delega a sub-flujos. Optimiza por categoría.
- **Parallelization** (sectioning/voting): subtareas independientes en paralelo, o múltiples intentos. "LLMs generalmente rinden mejor cuando cada consideración es manejada por una llamada LLM separada."
- **Orchestrator-workers**: el orquestador decide subtareas dinámicamente (vs predefinidas). Útil para tareas multi-archivo.
- **Evaluator-optimizer**: loop con feedback. Cuando hay criterios claros y el refinamiento iterativo mejora.
- **Autonomous agents**: problemas abiertos. Requiere madurez del LLM para usar tools confiable y recuperarse de errores. Trade-off: "autonomía genera costos más altos y potencial de errores compuestos."

**Simplicidad primero.** "Find the simplest possible solution, and only increase complexity when necessary." Considerar agregar complejidad **solo cuando mejora demostrable** los resultados.

**Tool design (Agent-Computer Interface).** Tanto esfuerzo en ACI como en HCI:
- Formato cercano a lo que el modelo vio naturalmente (evitar overhead de escaping, líneas numeradas, etc.)
- Documentación con ejemplos, edge cases, formato de input, límites vs otras tools
- Poka-yoke: "cambia argumentos para hacerlo más difícil cometer errores" (ej: requerir filepaths absolutos en lugar de relativos)
- Testing iterativo: correr muchos inputs y observar errores

**Disable infinite nesting.** "Subagents cannot spawn other subagents." Workflow con nested delegation → usar chain de subagents desde el main thread, o skills.

### Anti-patterns

- Subagents con `tools: *` cuando bastarían 3
- Un único agente "do-it-all" sin separación de roles
- Opus para tareas de lookup/validation (caro y lento)
- Haiku para decisiones arquitectónicas (sub-óptimo)
- Subagent que devuelve raw output en vez de summary destilado
- Tasks de research/exploration ejecutadas en main thread cuando deberían delegarse
- Agregar agentes sin validar que mejoran el outcome (complejidad sin pay-off)
- Frameworks de agentes sin entender el código subyacente

### Detectores derivados (Auditor D)

- `check_agent_tool_budget` — agentes con `tools: *` o lista excesiva sin justificación en el system prompt
- `check_agent_model_assignment` — Opus en validación (subagents de QA, frontmatter check, lookup) o Haiku en arquitectura (architect-like agents)
- `check_agent_description_specificity` — `description:` ambigua ("for various tasks", "general purpose") en agentes custom. Claude no sabe cuándo delegar.
- `check_subagent_usage_gap` — el harness define skills de exploration/research pero los invoca en main thread (heurística: skills con triggers de "investigar", "explorar", "auditar" sin instrucción de spawning subagent)
- `check_agent_redundancy` — múltiples agentes con responsabilidades solapadas (ej: 2 code-reviewers)

---

## 3. Hooks + Permissions + DoD Enforcement

### Principios

**Hooks automatizan reflejos, no Claude.** "Use hooks for actions that must happen every time with zero exceptions. Unlike CLAUDE.md instructions which are advisory, hooks are deterministic and guarantee the action happens." Si depende de que Claude se acuerde, falla.

**DoD codificado en hooks**, no en memoria del usuario. Lint, typecheck, ROADMAP-update, smoke tests — son hooks pre-commit / PreToolUse / PostToolUse, no notas en CLAUDE.md.

**Eventos de hooks útiles:**
- `PreToolUse` — validar antes de ejecutar (ej: bloquear DROP/DELETE en `db-reader` subagent)
- `PostToolUse` — correr linter después de edits
- `SubagentStart` / `SubagentStop` — setup/cleanup en main session
- `Stop` — al finalizar la sesión / agente

**Permission modes (de menos a más permisivo):**
- `default` — prompt en cada operación riesgosa
- `acceptEdits` — auto-accept edits en working directory
- `auto` — classifier model evalúa cada comando, bloquea scope escalation
- `dontAsk` — auto-deny (explícitamente allowed tools still work)
- `bypassPermissions` — sin prompts (cuidado: permite writes a `.git`, `.claude`, `.vscode`, etc.)
- `plan` — read-only exploration

**Allowlist sobre denylist** en `permissions`. Bash con patrón específico (`Bash(npm run lint:*)`), no Bash universal.

**Sin `--no-verify`** salvo casos excepcionales documentados. Si un hook falla, investigar el root cause; no bypassear.

**Hooks pueden bloquear con exit code 2** y feedback a Claude via stderr. Útil para validación condicional (ej: bloquear SQL writes en un subagent read-only).

### Anti-patterns

- Permission `Bash` sin patrón restrictivo (permite cualquier comando)
- Hooks declarados en `settings.json` con scripts ausentes en `.claude/hooks/`
- Contradicciones entre `settings.json` y `settings.local.json`
- Reglas de DoD enunciadas en CLAUDE.md sin hook que las enforce ("siempre actualizar ROADMAP" no es un hook, es una nota)
- `bypassPermissions` global por conveniencia (cualquier subagent puede tocar `.git`)
- Hooks que silencian errores en lugar de reportarlos a Claude

### Detectores derivados (Auditor D)

- `check_permission_breadth` — entries `Bash` o `Bash(*)` sin patrón restrictivo en `permissions.allow`
- `check_hook_dod_coverage` — DoD items declarados en CLAUDE.md (lint, typecheck, ROADMAP-update, tests) vs hooks activos que los enforzan. Items sin hook → riesgo de drift.
- `check_hook_scripts_match_settings` — cada script referenciado en `settings.json` existe en `.claude/hooks/` y es ejecutable
- `check_settings_contradictions` — keys con valores divergentes entre `settings.json` y `settings.local.json` (ej: `permissionMode` distinto)
- `check_bypass_permissions_usage` — uso de `bypassPermissions` en agentes que no lo justifican explícitamente en su system prompt
- `check_silent_hook_failures` — scripts de hooks con `2>/dev/null` o redirección que descarta errores

---

## 4. Feedback Loops + Observabilidad

### Principios

**Dar a Claude una forma de verificar su trabajo.** "Include tests, screenshots, or expected outputs so Claude can check itself. This is the single highest-leverage thing you can do." Sin criterios claros de éxito, el LLM produce algo que "luce bien" pero no funciona.

Estrategias:
- **Tests/lint/typecheck** como verificación automática
- **Screenshots** para UI (comparar output con diseño)
- **Stack traces y logs** reales en vez de descripciones vagas

**Address root causes, not symptoms.** Si el build falla, "fix it and verify the build succeeds. Address the root cause, don't suppress the error."

**Logging server-side estructurado por scope.** Convención: `console.error("[scope] <stage>:", err)` en cada catch de handler. Permite debug autónomo desde logs (sin contexto del usuario).

**Postmortems sistemáticos.** Después de errores en cadena → producir memorias o skills nuevos que cierran la clase de error. La pregunta correcta: "¿qué memoria/skill/hook prevendría que esto vuelva a pasar?"

**Memorias actualizadas.** Capturar tanto correcciones como confirmaciones. Memorias viejas con prácticas que cambiaron contaminan el razonamiento del LLM.

**Course-correct early and often.** "If you've corrected Claude more than twice on the same issue in one session, the context is cluttered with failed approaches. Run /clear and start fresh." En el harness: si el usuario corrigió 2 veces el mismo tipo de error en sesiones distintas, hay drift en memorias/skills.

**Audits archivados** como historia consultable. El próximo audit lee los 2-3 previos para identificar drift recurrente y decisiones ya tomadas.

### Anti-patterns

- Catches que silencian errores (`catch (e) {}`, `except: pass`)
- Hooks/skills sin testing iterativo (subir y ver qué pasa en prod)
- Memorias de feedback >180 días sin update cuando la práctica cambió
- Skills/agentes que el usuario corrigió varias veces sin que se generara memoria nueva
- Logs sin scope/stage (imposible debuggear desde Vercel/CloudWatch sin contexto de usuario)
- Verificar mediante "el LLM dice que está bien" (sin tests reales)
- Trust-then-verify gap: aceptar implementación plausible sin correr nada

### Detectores derivados (Auditor D)

- `check_silent_catches` — patrones `catch.*{}` o `catch.*pass` o `except:\s*pass` en código del proyecto
- `check_log_structure` — handlers de API con `catch` sin `console.error("[scope]" ...)` o equivalente del lenguaje
- `check_feedback_memory_staleness` — memorias de feedback con mtime >180 días y referencias a flujos que cambiaron (heurística: nombres de archivos/funciones que ya no existen)
- `check_postmortem_capture` — sesiones con errores recurrentes documentados (en audits previos) sin memoria/skill nueva generada después
- `check_verification_hooks` — features críticas (auth, DB, externos) sin hook de smoke test o test E2E asociado
- `check_audit_archive_health` — `.claude/audits/` con reportes pero sin patrón de archivado consistente (mezcla de formatos, fechas mal puestas)

---

## Cómo Auditor D usa este documento

1. Cada finding de la Sección D del reporte **debe citar** la sección de `BEST_PRACTICES.md` que viola. Formato: `[crítico] CLAUDE.md tiene 18KB y >60% es condicional → viola §1 (Context Engineering) — migrar reglas dominio-específicas a skills`.

2. Si un finding no puede citar una sección de este documento, **no se reporta** como best practice. Va a A/B/C si aplica como drift, o se omite.

3. Severidades sugeridas para Sección D:
   - **crítico**: viola principio que rompe seguridad o produce regresiones (silent catches en producción, `bypassPermissions` sin justificación, hooks de DoD ausentes para features de auth/DB)
   - **importante**: degrada calidad del harness (CLAUDE.md inflado, skills sin triggers claros, subagent con tools=`*`)
   - **menor**: oportunidad de mejora (skill candidato a partir, memoria vieja, etc.)

4. Si una sección de este documento queda "sin findings" en el audit, escribir `_Sin desviaciones detectadas vs §X._` para mantener el formato estable.

---

## Fuentes

- **Claude Code best practices** — https://code.claude.com/docs/en/best-practices (anteriormente en anthropic.com/engineering/claude-code-best-practices)
- **Building effective agents** — https://www.anthropic.com/research/building-effective-agents
- **Create custom subagents** — https://code.claude.com/docs/en/sub-agents
- **Claude Code skills** — https://code.claude.com/docs/en/skills
- **Hooks reference** — https://code.claude.com/docs/en/hooks
- **Permissions** — https://code.claude.com/docs/en/permissions

Fuentes complementarias a consultar en refrescos futuros:
- https://www.anthropic.com/engineering — engineering blog completo (posts nuevos sobre context engineering, multi-agent research system)
- https://code.claude.com/docs/en/how-claude-code-works — agentic loop, tools, context management
- https://code.claude.com/docs/llms.txt — índice completo de docs (consultar para descubrir páginas nuevas)
