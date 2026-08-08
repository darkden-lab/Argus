# Task — task-3-sincronizacion-github

**Estado:** ⬜ pendiente  
**Feature:** F-adopcion-sdd  
**Fase:** 2 — Operación externa  
**Deriva de:** [roadmap.md](../../roadmap.md)  
**GitHub:** [#130](https://github.com/darkden-lab/Argus/issues/130)

## Scope

Crear el Project V2 de Argus, sus campos, las sub-issues nativas y registrar los
identificadores reales. No cambia el contenido funcional de Argus.

## Criterios de aceptación

- [ ] Existe `Argus — Roadmap`.
- [ ] Existen campos `Spec`, `Status`, `Fase`, `Tipo`, `Inicio`, `Fin` y
  `Depende de`.
- [ ] Las cuatro tasks de adopción son sub-issues de #127.
- [ ] Los IDs reales sustituyen todos los `PENDIENTE`.
- [ ] Issue, Project e `INVENTORY.md` muestran 🔨 / In Progress.

## Invariantes y ataque

- Garantía: ninguna vista externa contradice al repositorio.
- Ataque: cerrar/mover una issue de prueba y comprobar cada campo de forma
  independiente.

## Archivos / servicios afectados

- `docs/sdd/github-project.md`
- GitHub Issues y Project V2

## Dependencias

- Depende de: task-1
- Bloquea a: task-4 y cierre de feature

## Validación

- Verificación manual del tablero y del árbol de sub-issues.
- Evidencia: IDs y capturas/enlaces en la issue.

## Prompts

- [ ] [prompt-1.md](./prompts/prompt-1.md) — provisionar y verificar GitHub.
