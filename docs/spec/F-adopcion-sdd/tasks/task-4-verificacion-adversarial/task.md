# Task — task-4-verificacion-adversarial

**Estado:** ⬜ pendiente  
**Feature:** F-adopcion-sdd  
**Fase:** 2 — Calidad y cierre  
**Deriva de:** [roadmap.md](../../roadmap.md)  
**GitHub:** [#131](https://github.com/darkden-lab/Argus/issues/131)

## Scope

Intentar romper la coherencia del sistema SDD y verificar que no se perdió
contexto técnico. No amplía el método con nuevas reglas.

## Criterios de aceptación

- [ ] Todos los enlaces relativos del árbol resuelven.
- [ ] No existen dos contratos operativos contradictorios.
- [ ] Estados coinciden entre spec, roadmap, tasks, inventario e issues.
- [ ] El Project refleja campos y dependencias reales.
- [ ] El contexto histórico de Claude sigue accesible.
- [ ] La PR recibe revisión y la feature solo se cierra tras merge verificado.

## Invariantes y ataque

- Cambiar un estado en un único lugar y confirmar que la checklist detecta la
  divergencia.
- Buscar una capacidad heredada marcada indebidamente como ✔️.
- Buscar enlaces rotos y rutas que escapen de la feature.
- Comparar el blob histórico de Claude con el archivo preservado.

## Archivos / servicios afectados

- Todo el árbol SDD de `F-adopcion-sdd`.
- `INVENTORY.md`.
- GitHub Issues y Project.

## Dependencias

- Depende de: task-2, task-3
- Bloquea a: cierre de #127

## Validación

- Evidencia adversarial escrita en la issue y en esta task.
- Checks documentales y revisión humana.

## Prompts

- [ ] [prompt-1.md](./prompts/prompt-1.md) — ejecutar ataque y cierre.
