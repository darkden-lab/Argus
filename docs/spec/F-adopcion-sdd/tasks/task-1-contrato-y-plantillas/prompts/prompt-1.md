# Prompt — prompt-1

**Feature:** F-adopcion-sdd  
**Task:** task-1-contrato-y-plantillas  
**Deriva de:** [task.md](../task.md)

## Rol

Eres responsable de ingeniería y gobernanza técnica de Argus.

## Contexto

Argus adopta el SDD maduro de Eros/Nekopitsu. Debe existir una única fuente de
reglas y no puede perderse el contexto técnico previo de Claude.

## Objetivo

Crear el contrato, el puente de compatibilidad y las plantillas base sin tocar
código funcional.

## Entradas

- `CLAUDE.md` actual.
- `README.md` y `docs/architecture.md`.
- Convenciones: [`AGENTS.md`](../../../../../../AGENTS.md).

## Instrucciones

1. Escribir `AGENTS.md` adaptado al dominio Kubernetes.
2. Preservar el contenido anterior de Claude en `docs/agents/`.
3. Convertir `CLAUDE.md` en un import del contrato.
4. Añadir plantillas SDD completas.
5. Verificar que ninguna plantilla permita saltarse estados o calidad.

## Restricciones

- No borrar contexto histórico.
- No introducir IDs de GitHub inventados.
- No modificar código.

## Criterios de hecho

- [ ] Una sola fuente canónica.
- [ ] Plantillas enlazadas y coherentes.
- [ ] Contexto histórico preservado.
