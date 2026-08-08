# Argus — Diseño de producto

**Estado:** 📝 en revisión  
**Fecha de reconstrucción:** 2026-08-08  
**Ámbito:** documento maestro previo a las specs.

> Este diseño se ha inferido de `README.md`, `docs/architecture.md`, el código y
> la documentación técnica existentes. No convierte automáticamente decisiones
> heredadas en decisiones aprobadas. Cada decisión `D-*` debe revisarse antes de
> que una nueva spec dependa de ella.

---

## 1. Qué es Argus

Argus es una consola de administración multi-clúster para Kubernetes que reúne
operación, observabilidad, extensibilidad y asistencia inteligente en una sola
superficie. Combina un backend Go, un frontend Next.js, agentes gRPC opcionales,
PostgreSQL, integración con Kafka y plugins para capacidades del ecosistema
Kubernetes.

**Promesa de producto propuesta:** *operar varios clústeres desde un único lugar
sin perder control, trazabilidad ni límites de seguridad.*

## 2. Usuarios principales

- Equipos de plataforma y SRE que administran varios clústeres.
- Operadores que necesitan acciones frecuentes sin mantener una colección de
  herramientas inconexas.
- Administradores de seguridad que requieren RBAC, auditoría y trazabilidad.
- Equipos pequeños que quieren una experiencia integrada y desplegable por sí
  mismos.

## 3. Principios de diseño

| ID | Principio | Consecuencia |
|----|-----------|--------------|
| P1 | **Seguridad por defecto** | toda operación se evalúa con autenticación, autorización y mínimo privilegio |
| P2 | **El clúster y el namespace son fronteras** | cachés, eventos, permisos y herramientas nunca mezclan contextos |
| P3 | **Destrucción explícita** | las operaciones mutantes peligrosas requieren intención y confirmación visibles |
| P4 | **Auditable de extremo a extremo** | cada mutación relevante puede atribuirse a actor, alcance y resultado |
| P5 | **Conectividad gradual** | kubeconfig y agente son vías compatibles; la ausencia de componentes opcionales no rompe el núcleo |
| P6 | **API antes que pantalla** | UI, CLI y automatización se apoyan en contratos coherentes y documentados |
| P7 | **Extensible sin debilitar el núcleo** | un plugin amplía capacidades sin saltarse RBAC, auditoría ni aislamiento |
| P8 | **Fallar en voz alta** | errores parciales, dependencias caídas y estados inciertos se muestran; no se simula éxito |
| P9 | **IA con límites verificables** | las herramientas de escritura requieren confirmación y respetan las mismas políticas que un usuario |
| P10 | **Operable por el propio equipo** | despliegue, actualización, backup y recuperación forman parte de la experiencia |

## 4. Decisiones reconstruidas

Todas están **inferidas y pendientes de aprobación**.

| ID | Decisión | Motivo observado | Debe verificar |
|----|----------|------------------|----------------|
| D-01 | Backend principal en Go y frontend Next.js | separación clara entre control plane y experiencia web | límites de responsabilidad y ciclo de releases |
| D-02 | PostgreSQL es la fuente persistente y pgvector soporta RAG | unifica configuración, auditoría y memoria semántica | retención, backup y borrado |
| D-03 | Los agentes gRPC son la vía preferente cuando no se quiere subir kubeconfig | reduce exposición de credenciales y permite conexión saliente | identidad, rotación y revocación del agente |
| D-04 | REST + streaming nativo cubren interacción síncrona y tiempo real | evita acoplar toda la plataforma a un único protocolo | contrato definitivo entre WebSocket/SSE |
| D-05 | Kafka es opcional y existe un modo local/in-memory | mantiene una experiencia de desarrollo y despliegue pequeño | garantías distintas de entrega y recuperación |
| D-06 | Los plugins incorporados se ejecutan dentro del backend | simplifica integración y distribución | aislamiento de fallos y superficie de confianza |
| D-07 | RBAC se aplica por clúster y namespace | refleja la frontera operativa real de Kubernetes | coherencia entre API, plugins, terminal e IA |
| D-08 | Las herramientas de IA de escritura usan confirmación | evita que una recomendación se convierta en mutación implícita | cobertura completa de operaciones peligrosas |
| D-09 | Helm es la vía principal de producción y Compose la de desarrollo | encaja con el producto y su público | estrategia soportada de upgrades y rollback |
| D-10 | La licencia limita el uso comercial por número de clústeres | monetización alineada con valor operativo | enforcement, UX y compatibilidad legal |

## 5. Alcance actual reconstruido

### Núcleo

- gestión de varios clústeres;
- autenticación local y OIDC;
- RBAC, auditoría y configuración inicial;
- recursos Kubernetes y eventos en tiempo real;
- terminal web y acceso por CLI;
- agentes para conexión desde clústeres;
- plugins integrados;
- notificaciones;
- asistente de IA con RAG y herramientas;
- despliegue con Docker y Helm.

### Fuera de alcance hasta una spec explícita

- marketplace de plugins de terceros no confiables;
- control plane gestionado por darkden-lab;
- sustitución completa de herramientas GitOps;
- ejecución autónoma de cambios destructivos por IA;
- garantías de alta disponibilidad o disaster recovery no documentadas;
- federación entre instalaciones independientes.

## 6. Mapa inicial de features

Estas features representan capacidades existentes que necesitan spec
retroactiva antes de evolucionar:

| Feature propuesta | Capacidad |
|-------------------|-----------|
| `F-cluster-lifecycle` | alta, conexión, estado y retirada de clústeres |
| `F-agent-connectivity` | registro, canal gRPC y operación del agente |
| `F-auth-oidc-rbac` | autenticación, OIDC y autorización |
| `F-audit-security` | auditoría, secretos, middleware y controles de seguridad |
| `F-kubernetes-resources` | consulta y mutación de recursos |
| `F-realtime-events` | WebSocket/SSE y watches |
| `F-plugin-platform` | motor y plugins integrados |
| `F-web-terminal` | terminal, exec y controles |
| `F-ai-assistant` | proveedores, RAG, memoria y herramientas |
| `F-notifications` | broker, preferencias y canales |
| `F-cli` | experiencia de línea de comandos |
| `F-deployment-operations` | Compose, Helm, migraciones, upgrades y rollback |
| `F-pvc-browser` | navegación y operaciones sobre volúmenes |
| `F-licensing` | límites de uso y licencia comercial |

## 7. Riesgos de producto

| Riesgo | Impacto | Tratamiento exigido |
|--------|---------|----------------------|
| una acción se ejecuta en el clúster equivocado | crítico | contexto visible, aislamiento y pruebas adversariales |
| un plugin o herramienta de IA evita RBAC/auditoría | crítico | middleware común y tests de bypass |
| exposición de kubeconfigs o tokens | crítico | cifrado, redacción, rotación y mínimos privilegios |
| diferencias entre REST, streaming, CLI y UI | alto | contratos y pruebas de compatibilidad |
| degradación silenciosa sin Kafka, OIDC o agente | alto | estados explícitos y modos de fallo documentados |
| una actualización rompe esquema o rollback | alto | expand/contract y runbooks verificados |
| la amplitud del producto diluye el flujo principal | medio | mapa de journeys y priorización por specs |
| documentación describe una arquitectura anterior | medio | auditoría retroactiva y fuente de verdad definida |

## 8. Preguntas que bloquean la aprobación

- ¿Cuál es el journey principal que define que Argus “funciona” para un equipo?
- ¿Qué operaciones se consideran destructivas y qué confirmación requiere cada
  una?
- ¿Cuál es la frontera definitiva entre WebSocket y SSE?
- ¿Qué garantías ofrece el modo sin Kafka?
- ¿Cuál es el modelo de confianza de plugins futuros?
- ¿Qué SLO, backup, restore y upgrade se consideran soportados?
- ¿Cómo se aplica y comunica exactamente la licencia?

Las respuestas deben convertirse en decisiones `D-*` o specs; no quedar solo en
conversación.
