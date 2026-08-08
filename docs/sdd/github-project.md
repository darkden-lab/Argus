# Sincronización SDD con GitHub — Argus

**Estado:** ⬜ pendiente de provisionar  
**Feature de adopción:** [#127](https://github.com/darkden-lab/Argus/issues/127)

Este documento contiene los identificadores operativos del Project V2 de
Argus. `AGENTS.md` define la política; aquí viven únicamente datos específicos
del repositorio y el procedimiento verificable.

## Project

| Dato | Valor |
|------|-------|
| Nombre previsto | `Argus — Roadmap` |
| Número | `PENDIENTE` |
| Project ID | `PENDIENTE` |
| Owner | `darkden-lab` |

## Campos obligatorios

| Campo | ID | Opciones |
|-------|----|----------|
| `Spec` | `PENDIENTE` | Pendiente, Revisión, Aprobada, Implementando, Hecho |
| `Status` | `PENDIENTE` | Todo, In Progress, Done |
| `Fase` | `PENDIENTE` | se define por roadmap |
| `Tipo` | `PENDIENTE` | Código, Documentación, Operación, Seguridad |
| `Inicio` | `PENDIENTE` | fecha |
| `Fin` | `PENDIENTE` | fecha |
| `Depende de` | `PENDIENTE` | relación |

## Bootstrap de `F-adopcion-sdd`

La issue padre existe como `#127`. Antes de cerrar la feature deben existir y
estar vinculadas como sub-issues nativas:

- [#128](https://github.com/darkden-lab/Argus/issues/128) — `task-1-contrato-y-plantillas`
- [#129](https://github.com/darkden-lab/Argus/issues/129) — `task-2-diseno-e-inventario`
- [#130](https://github.com/darkden-lab/Argus/issues/130) — `task-3-sincronizacion-github`
- [#131](https://github.com/darkden-lab/Argus/issues/131) — `task-4-verificacion-adversarial`

La ausencia temporal de Project y sub-issues es una excepción de arranque, no
un modelo operativo válido.

## Checklist de provisionado

- [ ] Crear Project V2 `Argus — Roadmap`.
- [ ] Crear todos los campos y opciones.
- [ ] Registrar IDs reales en este documento.
- [ ] Añadir `#127` al Project.
- [ ] Vincular #128–#131 como sub-issues nativas.
- [ ] Asignar `Spec = Implementando` y `Status = In Progress`.
- [ ] Configurar fechas y dependencias del roadmap.
- [ ] Verificar manualmente que issue, Project e `INVENTORY.md` coinciden.

## Regla de cierre

Mientras exista cualquier `PENDIENTE` en las tablas anteriores,
`F-adopcion-sdd` y sus tasks de sincronización/verificación permanecen en 🔨 o
⬜; nunca en ✔️.
