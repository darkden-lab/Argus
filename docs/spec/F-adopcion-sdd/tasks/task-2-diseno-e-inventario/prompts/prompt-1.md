# Prompt — prompt-1

**Feature:** F-adopcion-sdd  
**Task:** task-2-diseno-e-inventario  
**Deriva de:** [task.md](../task.md)

## Rol

Eres product engineer de una plataforma de operación Kubernetes.

## Contexto

El producto existe antes que su disciplina SDD. Debes reconstruir intención sin
confundir documentación heredada con decisiones aprobadas.

## Objetivo

Producir diseño inicial e inventario retroactivo trazables.

## Entradas

- `README.md`.
- `docs/architecture.md`.
- contexto técnico preservado.
- Convenciones: [`AGENTS.md`](../../../../../../AGENTS.md).

## Instrucciones

1. Formular promesa, usuarios y principios.
2. Extraer decisiones como `D-*` y marcarlas inferidas.
3. Registrar riesgos y preguntas bloqueantes.
4. Agrupar capacidades existentes en features `F-*`.
5. Mantener todas las heredadas en ⬜ hasta su reconstrucción.

## Restricciones

- No aprobar decisiones por inferencia.
- No marcar código heredado como ✔️.
- No inventar garantías operativas.

## Criterios de hecho

- [ ] Diseño en 📝.
- [ ] Inventario único y conservador.
- [ ] Riesgos y dudas explícitos.
