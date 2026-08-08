# Roadmap — F-adopcion-sdd

**Estado:** 🔨 en implementación  
**Deriva de:** [spec.md](./spec.md)  
**GitHub:** [#127](https://github.com/darkden-lab/Argus/issues/127)

## Fase 1 — Fundamentos

| Task | Estado | Depende de | GitHub | Descripción |
|------|:------:|------------|--------|-------------|
| [task-1-contrato-y-plantillas](./tasks/task-1-contrato-y-plantillas/task.md) | 🔨 | — | [#128](https://github.com/darkden-lab/Argus/issues/128) | contrato canónico, puente y plantillas |
| [task-2-diseno-e-inventario](./tasks/task-2-diseno-e-inventario/task.md) | 🔨 | task-1 | [#129](https://github.com/darkden-lab/Argus/issues/129) | reconstrucción inicial de producto y capacidades |

## Fase 2 — Operación externa

| Task | Estado | Depende de | GitHub | Descripción |
|------|:------:|------------|--------|-------------|
| [task-3-sincronizacion-github](./tasks/task-3-sincronizacion-github/task.md) | ⬜ | task-1 | [#130](https://github.com/darkden-lab/Argus/issues/130) | Project V2, campos y sub-issues |
| [task-4-verificacion-adversarial](./tasks/task-4-verificacion-adversarial/task.md) | ⬜ | task-2, task-3 | [#131](https://github.com/darkden-lab/Argus/issues/131) | atacar coherencia, enlaces y pérdida de contexto |

## Orden y dependencias

Las tasks 1 y 2 se entregan juntas en la PR de bootstrap. La task 3 requiere
operaciones de GitHub Project y vinculación de sub-issues. La task 4 solo puede
cerrarse después de verificar tanto el árbol del repositorio como su proyección
externa.

## Hitos y fechas

| Hito | Inicio | Fin | Evidencia |
|------|--------|-----|-----------|
| bootstrap documental | 2026-08-08 | pendiente | PR de adopción |
| sincronización externa | pendiente | pendiente | Project + sub-issues |
| cierre verificado | pendiente | pendiente | checklist task-4 |
