# Task — task-2-diseno-e-inventario

**Estado:** 🔨 en implementación  
**Feature:** F-adopcion-sdd  
**Fase:** 1 — Fundamentos  
**Deriva de:** [roadmap.md](../../roadmap.md)  
**GitHub:** [#129](https://github.com/darkden-lab/Argus/issues/129)

## Scope

Reconstruir un diseño maestro inicial y registrar todas las capacidades
heredadas como pendientes de spec retroactiva. No aprobar decisiones de producto
ni declarar features existentes como verificadas.

## Criterios de aceptación

- [x] `docs/product/README.md` contiene visión, principios, decisiones y riesgos.
- [x] Las decisiones inferidas están señaladas como pendientes.
- [x] `INVENTORY.md` es el índice único.
- [x] Las capacidades existentes figuran como ⬜.
- [ ] El responsable de producto revisa preguntas bloqueantes.

## Invariantes y ataque

- Garantía: existencia en código no equivale a ✔️.
- Ataque: buscar afirmaciones que presenten inferencias como hechos aprobados.

## Archivos / servicios afectados

- `docs/product/README.md`
- `INVENTORY.md`

## Dependencias

- Depende de: task-1
- Bloquea a: specs retroactivas y task-4

## Validación

- Verificación documental contra `README.md` y `docs/architecture.md`.
- Evidencia: decisiones marcadas y mapa de features.

## Prompts

- [x] [prompt-1.md](./prompts/prompt-1.md) — reconstruir diseño e inventario.
