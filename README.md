# harness-audit (template portable)

Skill agnóstico para auditar un proyecto Claude Code desde 4 lentes: consistencia interna, drift con la realidad, higiene operacional, y best practices vs canon Anthropic. Pensado para copiarse a `.claude/skills/` de cualquier proyecto.

Es una versión generalizada del skill `harness-maintenance` (específico de administracion-programon). Lo nuevo: auto-discovery del proyecto destino + sección de calidad del harness contra docs oficiales de Anthropic.

## Estructura

```
harness-audit/
├── SKILL.md                  # Skill principal (4 lentes, 6 fases)
├── BEST_PRACTICES.md         # Snapshot curado de fuentes Anthropic
├── PROJECT_PROFILE.md.example  # Referencia de qué campos lleva el perfil
└── README.md                 # Este archivo
```

Al copiarse a un proyecto destino, el skill genera un cuarto archivo:

```
.claude/skills/harness-audit/
├── SKILL.md
├── BEST_PRACTICES.md
├── PROJECT_PROFILE.md.example
├── PROJECT_PROFILE.md          # Generado por Fase 0 en el primer run
└── README.md
```

## Cómo usar en un proyecto nuevo

1. **Copiar la carpeta entera** a `.claude/skills/harness-audit/` del proyecto destino:

   ```bash
   cp -r /Users/joaquin/Projects/administracion-programon/.claude/templates/harness-audit \
         /Users/joaquin/Projects/<otro-proyecto>/.claude/skills/harness-audit
   ```

2. **Abrir el proyecto destino con Claude Code** y decir:

   ```
   auditá el harness
   ```

   o invocar directamente:

   ```
   /harness-audit
   ```

3. **Primer run = bootstrap.** El skill detecta que no existe `PROJECT_PROFILE.md` y corre Fase 0:
   - Escanea estructura del proyecto (`package.json`, `CLAUDE.md`, carpeta de docs, `.claude/`, etc.)
   - Detecta stack y subsistema principal
   - Mapea doc ↔ código heurísticamente
   - Genera `PROJECT_PROFILE.md` con los valores detectados
   - Muestra resumen y ofrece arrancar el audit completo

4. **Revisar el perfil generado** y ajustarlo a mano si hace falta (los placeholders mal inferidos, mapeos faltantes, etc.). El skill respeta lo que tenga el perfil en runs siguientes.

5. **Runs siguientes = audit normal.** Mismo trigger ("auditá el harness"), salta directo a Fase 1 leyendo el perfil. Genera `HARNESS_AUDIT_<fecha>.md` en raíz con secciones A/B/C/D.

6. **Aplicar el reporte** diciendo "dale" o "aplicá lo del audit" → Fase 5 ejecuta las tareas, archiva el reporte completado en `.claude/audits/`.

## Refrescar el snapshot de best practices

Cuando Anthropic publique algo relevante (post nuevo, cambios en docs):

```
refrescá el best practices del harness-audit
```

→ Fase 6 hace WebFetch a las URLs canon listadas al final de `BEST_PRACTICES.md` y re-destila el snapshot. El skill lo hace solo, no hay que editarlo a mano.

## Las 4 lentes

| Lente | Pregunta que responde | Auditor |
|-------|----------------------|---------|
| Consistencia interna | ¿Las entidades del harness se contradicen entre sí? | A, B, C |
| Drift con la realidad | ¿Las referencias apuntan a cosas que cambiaron o no existen? | A, B, C |
| Higiene operacional | ¿Hay archivos viejos, logs sin rotar, dirs legacy? | A, B, C |
| Best practices vs canon | ¿El diseño del harness cumple lo que recomienda Anthropic? | **D** (nueva) |

Auditor D es lo que diferencia este skill del original. Compara el harness contra principios destilados de:
- Claude Code best practices (docs oficiales)
- Building Effective Agents (post fundacional)
- Subagents docs (docs oficiales)

Cada finding de D **cita** la sección de `BEST_PRACTICES.md` que viola (§1 a §4). Sin cita, no se reporta.

## Diferencias vs el skill original (`harness-maintenance`)

| | harness-maintenance | harness-audit |
|---|---|---|
| Acoplamiento | Hard-coded a administracion-programon | Agnóstico, auto-discovery en primer run |
| Lentes | 3 (consistencia, drift, higiene) | 4 (+ best practices) |
| Auditores | 3 (A/B/C) | 4 (A/B/C/D) |
| Detección de calidad de diseño | No | Sí (Sección D contra BEST_PRACTICES.md) |
| Refresh de fuentes oficiales | N/A | Sí (Fase 6 con WebFetch) |
| Historial de auditorías | Archivado en `.claude/audits/` | Mismo, + uso activo: Fase 1 lee los 2-3 últimos antes de arrancar |

Ambos skills pueden convivir en el mismo proyecto sin conflicto (nombres distintos, archivos separados).

## Convenciones

- El skill no toca código fuera de `.claude/` salvo el reporte en raíz y, en modo apply, los archivos que el plan declare explícitamente.
- En modo audit, **nunca** modifica nada — solo lee y reporta.
- En modo apply, **siempre** pide confirmación antes de operaciones destructivas (drop tabla, `rm`, modificar `settings.json`).
- Si un finding de Sección D requiere refactor >300 LOC, se marca como "escalation: agent `architect`" en vez de incluirse en el plan automático.

## Troubleshooting

**El skill no se activa con "auditá el harness".**
Verificar que `SKILL.md` está en `.claude/skills/harness-audit/` (no en `.claude/templates/`) y que el frontmatter tiene `user-invocable: true`. Reiniciar Claude Code si hace falta (los skills se cargan al inicio de sesión).

**Fase 0 genera un perfil mal inferido.**
Editar `PROJECT_PROFILE.md` a mano. La estructura está documentada en `PROJECT_PROFILE.md.example`. El skill respeta lo que esté en el perfil — no lo sobrescribe en runs siguientes.

**Auditor B no aplica (proyecto sin subsistema diferenciado).**
Poner `Nombre: none` en la sección "Capas del sistema" del perfil. El reporte saltará la Sección B y escribirá `_No aplica en este proyecto._`.

**WebFetch falla en Fase 6 (refresh).**
Si una URL canon cambió de path (redirect 308/301), el skill lo detecta y reporta el nuevo path. Actualizar manualmente la sección "Fuentes" del `BEST_PRACTICES.md` con la URL nueva y re-correr el refresh.

**El reporte tiene falsos positivos recurrentes.**
No hay reglas persistentes que el skill pueda aprender automáticamente, pero Fase 1 lee los 2-3 últimos audits archivados antes de arrancar. Si un finding ya fue descartado en runs previos con un comentario claro en el plan ("decisión: ignorar — razón X"), el LLM lo respeta en el siguiente run.
