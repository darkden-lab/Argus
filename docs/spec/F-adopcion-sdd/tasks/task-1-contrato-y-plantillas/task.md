# Task — task-1-contrato-y-plantillas

**Estado:** 🔨 en implementación  
**Feature:** F-adopcion-sdd  
**Fase:** 1 — Fundamentos  
**Deriva de:** [roadmap.md](../../roadmap.md)  
**GitHub:** [#128](https://github.com/darkden-lab/Argus/issues/128)

## Scope

Crear el contrato canónico `AGENTS.md`, convertir `CLAUDE.md` en puente sin
perder su contexto previo y añadir las cuatro plantillas SDD. No cambia código.

## Criterios de aceptación

- [x] `AGENTS.md` define jerarquía, estados, sincronización y calidad.
- [x] `CLAUDE.md` importa `AGENTS.md`.
- [x] El contenido previo queda accesible en `docs/agents/`.
- [x] Existen plantillas de spec, roadmap, task y prompt.
- [ ] La PR confirma que todos los enlaces son válidos.

## Invariantes y ataque

- Garantía: existe una sola fuente de reglas.
- Ataque: buscar reglas contradictorias en el puente, contexto heredado y
  plantillas.

## Archivos / servicios afectados

- `AGENTS.md`
- `CLAUDE.md`
- `docs/agents/legacy-claude-context.md`
- `docs/spec/_templates/*`

## Dependencias

- Depende de: —
- Bloquea a: task-2, task-3

## Validación

- Build/lint: no aplica a código.
- Tests: validación de enlaces Markdown.
- Cobertura: no aplica.
- Verificación manual: confirmar import y precedencia.
- Evidencia: diff de la PR.

## Prompts

- [x] [prompt-1.md](./prompts/prompt-1.md) — implantar contrato y plantillas.
