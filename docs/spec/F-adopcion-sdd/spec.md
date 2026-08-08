# Spec — F-adopcion-sdd

**Estado:** 🔨 en implementación  
**Autor:** Ignacio / darkden-lab  
**Fecha:** 2026-08-08  
**Feature ID:** F-adopcion-sdd  
**Deriva de:** [`docs/product/`](../../product/README.md)  
**GitHub:** [#127](https://github.com/darkden-lab/Argus/issues/127)

## 1. Problema

Argus contiene una plataforma amplia y documentación técnica útil, pero no
dispone de una cadena única y obligatoria que conecte decisiones de producto,
features, unidades ejecutables, evidencia de calidad y planificación externa.
Esto permite que el código y el tablero diverjan y dificulta reconstruir por qué
existe cada capacidad.

## 2. Objetivos

- Adoptar el método SDD maduro de Eros/Nekopitsu sin copiar decisiones de
  dominio que no pertenecen a Argus.
- Convertir `AGENTS.md` en contrato canónico y `CLAUDE.md` en puente.
- Introducir diseño de producto, plantillas, inventario y una feature completa
  de bootstrap.
- Preparar sincronización obligatoria con issues, sub-issues y Project V2.
- Registrar capacidades existentes como deuda de trazabilidad, no como features
  verificadas.

## 3. No-objetivos

- Reescribir el código actual.
- Declarar aprobadas decisiones inferidas.
- Crear de golpe specs retroactivas para todas las capacidades.
- Cambiar arquitectura, licencia, despliegue o APIs durante esta adopción.

## 4. Diseño propuesto

La adopción introduce cuatro capas:

1. `docs/product/README.md` como diseño maestro.
2. `docs/spec/` con jerarquía spec → roadmap → task → prompt.
3. `INVENTORY.md` como índice único.
4. GitHub como proyección externa obligatoria, configurada en
   `docs/sdd/github-project.md`.

El contexto técnico heredado de `CLAUDE.md` se conserva sin mantener dos
contratos operativos: se archiva en `docs/agents/legacy-claude-context.md` y
Claude importa `AGENTS.md`.

## 5. Alineación con producto y arquitectura

El cambio es documental y de proceso. No altera backend, frontend, agente,
CLI, contratos ni despliegue. El diseño inicial se deriva de la arquitectura
existente y marca sus decisiones como inferidas.

## 6. Seguridad y privacidad

La adopción incorpora una etapa adversarial obligatoria orientada a RBAC,
aislamiento de clúster, secretos, terminal, agentes e IA. No introduce secretos
ni datos de producción.

## 7. Observabilidad y operación

La salud del método se observa mediante coherencia entre encabezados,
`INVENTORY.md`, issues y Project. Los valores `PENDIENTE` del documento de
sincronización bloquean el cierre.

## 8. Alternativas consideradas

- **Copiar solo plantillas:** descartado; no crea contrato ni disciplina.
- **Mantener `CLAUDE.md` como segunda fuente:** descartado; genera divergencia.
- **Marcar capacidades existentes como hechas:** descartado; confunde existencia
  con trazabilidad y verificación.
- **Sin GitHub Project:** descartado como estado final; impide una vista externa
  fiable.

## 9. Criterios de aceptación

- [x] Existe `AGENTS.md` canónico.
- [x] `CLAUDE.md` importa el contrato y conserva el contexto previo.
- [x] Existen diseño inicial, inventario y plantillas.
- [x] La adopción tiene spec, roadmap, tasks y prompts.
- [x] Las issues de task #128–#131 existen.
- [ ] #128–#131 están vinculadas como sub-issues nativas.
- [ ] Existe Project V2 con campos e IDs registrados.
- [ ] Se ejecuta verificación adversarial de enlaces, estados y coherencia.
- [ ] La PR se revisa y se integra sin pérdida de documentación.

## 10. Riesgos y mitigaciones

| Riesgo | Impacto | Mitigación |
|--------|---------|------------|
| burocracia sin valor | medio | tasks pequeñas, criterios medibles y plantillas |
| diseño inferido tratado como verdad | alto | estado 📝 y preguntas bloqueantes |
| tablero desincronizado desde el inicio | alto | cierre bloqueado por IDs pendientes |
| pérdida de contexto de Claude | medio | conservar blob original en `docs/agents/` |
