# Argus — Inventario de features

**Última actualización:** 2026-08-08  
**Fuente de verdad:** este archivo + los encabezados de cada artefacto SDD.

## Leyenda

| Estado | Significado |
|--------|-------------|
| ⬜ | pendiente de spec o reconstrucción |
| 📝 | spec en revisión |
| ✅ | spec aprobada |
| 🔨 | en implementación |
| ✔️ | hecho y verificado con trazabilidad completa |

> “Existe en código” no equivale a ✔️. Las capacidades heredadas permanecen ⬜
> hasta reconstruir diseño, spec, roadmap, tasks, evidencia y reflejo en GitHub.

## Features

| Feature | Estado | Spec | GitHub | Evidencia existente / siguiente paso |
|---------|:------:|------|--------|--------------------------------------|
| `F-adopcion-sdd` | 🔨 | [`spec.md`](docs/spec/F-adopcion-sdd/spec.md) | [#127](https://github.com/darkden-lab/Argus/issues/127) | implantar contrato, diseño, inventario y sincronización |
| `F-cluster-lifecycle` | ⬜ | pendiente | pendiente | gestores de clúster y APIs existentes; reconstruir invariantes |
| `F-agent-connectivity` | ⬜ | pendiente | pendiente | agente y gRPC existentes; reconstruir registro, identidad y revocación |
| `F-auth-oidc-rbac` | ⬜ | pendiente | pendiente | JWT/OIDC/RBAC existentes; especificar fronteras y fallos |
| `F-audit-security` | ⬜ | pendiente | pendiente | auditoría, cifrado y middleware existentes |
| `F-kubernetes-resources` | ⬜ | pendiente | pendiente | handlers CRUD y vistas de recursos existentes |
| `F-realtime-events` | ⬜ | pendiente | pendiente | watches y transporte en tiempo real; aclarar contrato actual |
| `F-plugin-platform` | ⬜ | pendiente | pendiente | motor y plugins integrados existentes |
| `F-web-terminal` | ⬜ | pendiente | pendiente | modos smart/raw y controles existentes |
| `F-ai-assistant` | ⬜ | pendiente | pendiente | RAG, proveedores, agentes y herramientas existentes |
| `F-notifications` | ⬜ | pendiente | pendiente | broker, preferencias y canales existentes |
| `F-cli` | ⬜ | pendiente | pendiente | CLI existente |
| `F-deployment-operations` | ⬜ | pendiente | pendiente | Docker, Helm, CI y migraciones existentes |
| `F-pvc-browser` | ⬜ | pendiente | pendiente | navegador de PVC existente |
| `F-licensing` | ⬜ | pendiente | pendiente | licencia y límites comerciales descritos |

## Reglas

1. Una feature nueva se añade aquí al crear su carpeta.
2. El estado cambia en el mismo commit que el artefacto correspondiente.
3. Una feature heredada no se marca ✔️ solo porque esté desplegada.
4. El cierre exige issue padre, sub-issues, Project y evidencia de las cinco
   etapas de calidad.
