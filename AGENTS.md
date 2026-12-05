# AGENTS.md

Instrucciones para agentes en este repositorio. Los detalles de proceso están en [.claude/CLAUDE.md](.claude/CLAUDE.md); si no coinciden con el código, manda el código.

## Código primero
**Code explains what is happening. Docs explain why.** Docs = ADRs y glossary.
El código (fuentes, tests, config, CI) es la fuente de verdad. Los docs, ADR y glossary son complementarios y pueden estar desactualizados: si no coinciden con el código, seguí el código, anotá la diferencia en una línea y no frenes el trabajo. Un error se diagnostica corriendo algo que lo reproduzca, no leyendo docs. Al dueño, respondé en 2-3 renglones: qué ves y qué vas a hacer; si hace falta más, grill-me de a una pregunta.

## Agent Skills (Vercel Agent Skills + mattpocock/skills)

Skills instaladas en `.agents/skills/` y `.claude/skills/` (lockfile: `skills-lock.json`).
- **Vercel Agent Skills:** `react-best-practices`, `web-design-guidelines`, `deploy-to-vercel`, `composition-patterns`, `react-view-transitions`, `vercel-optimize`, etc. ([vercel.com/docs/agent-resources/skills](https://vercel.com/docs/agent-resources/skills)).
- **Matt Pocock Skills:** `tdd`, `codebase-design`, `domain-modeling`, `diagnosing-bugs`, `to-spec`, `to-tickets`, `triage`, etc. ([github.com/mattpocock/skills](https://github.com/mattpocock/skills)).
Reinstalar o actualizar: `npm run skills:install` o `npm run skills:update`.

### Issue tracker

GitHub Issues vía `gh`. Ver [docs/agents/issue-tracker.md](docs/agents/issue-tracker.md).

### Triage labels

Vocabulario en [docs/agents/triage-labels.md](docs/agents/triage-labels.md).

### Domain docs

Single-context: el glosario canónico es [GLOSSARY.md](GLOSSARY.md) y se mantiene al día. Reglas de dominio: `CONTEXT.md`, `.claude/context.md`, `.claude/rules/domain.md`. Ver [docs/agents/domain.md](docs/agents/domain.md).

### Loop Engineering (obligatorio para loops)

Antes de construir un loop, leé [docs/LOOP-ENGINEERING.md](docs/LOOP-ENGINEERING.md) y pasá el test de 4 condiciones. Templates: [docs/templates/STATE.md](docs/templates/STATE.md), [docs/templates/VISION.md](docs/templates/VISION.md). Anti-patterns: [docs/ANTI-PATTERNS.md](docs/ANTI-PATTERNS.md). Gates: [docs/LOOP-GATES.md](docs/LOOP-GATES.md).

### Ciclo de tareas (obligatorio)

Para planificar o implementar, consultá (sin frenar el trabajo) [.claude/rules/mattpocock-task-cycle.md](.claude/rules/mattpocock-task-cycle.md) y el skill [.claude/skills/skill-mattpocock-cycle/SKILL.md](.claude/skills/skill-mattpocock-cycle/SKILL.md).

### gstack (Garry Tan — recomendado)

Instalación global (modo team): `pnpm run gstack:install` o `claudio gstack install`. Ver sección **gstack** en [.claude/CLAUDE.md](.claude/CLAUDE.md). Skills: `/review`, `/ship`, `/qa`, `/browse`, `/office-hours`, etc.

### Auto-Audit Loop (sistema de análisis automático)

Sistema de loops que activa automáticamente agentes expertos según el tipo de archivo modificado. Ver [.claude/skills/auto-audit-loop/SKILL.md](.claude/skills/auto-audit-loop/SKILL.md). Comando: `/auto-audit`. Hook: `03-auto-audit-trigger.sh` se activa después de cada edición. Cron job diario a las 9am. Reportes HTML en `.claude/logs/auto-audit/reports/`.
