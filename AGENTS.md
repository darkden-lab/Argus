# AGENTS.md

Guía operativa canónica de **Argus**, el panel de administración multi-clúster
de Kubernetes de darkden-lab. Estas normas son obligatorias para cualquier
trabajo humano o automatizado sobre este repositorio.

Este archivo es la única fuente de reglas de trabajo. Codex, OpenCode y agentes
compatibles lo leen directamente; Claude Code lo importa desde `CLAUDE.md`.
El contexto técnico heredado de Claude se conserva en
[`docs/agents/legacy-claude-context.md`](docs/agents/legacy-claude-context.md),
pero no puede contradecir este contrato.

---

## 1. Diseño de producto antes que specs

Por encima de las features vive el diseño maestro en
[`docs/product/`](docs/product/README.md): visión, principios, decisiones,
arquitectura de producto, alcance y mapa de capacidades.

Las specs se derivan de ese diseño. Si una feature exige contradecir una
decisión de producto, primero se modifica y aprueba el diseño; nunca se
“corrige” la contradicción solo en código.

El diseño inicial de Argus se reconstruyó de forma retroactiva a partir del
código y la documentación existentes. Toda decisión marcada como **inferida**
necesita revisión explícita antes de considerarse aprobada.

---

## 2. Principio rector: desarrollo dirigido por specs

**Nada nuevo se implementa sin pasar por la jerarquía SDD.** Cada cambio debe
ser trazable hasta una spec aprobada que explique qué problema resuelve y por
qué existe.

```text
docs/product/
     │
     ▼
spec.md ──derivar──▶ roadmap.md ──derivar──▶ tasks/<task-N>/task.md
                                                   │
                                                   └──derivar──▶ prompts/<prompt-M>.md
```

| Artefacto | Responde a | Deriva de |
|-----------|-------------|-----------|
| `docs/product/*` | Qué producto construimos y qué decisiones lo gobiernan | evidencia de producto y arquitectura |
| `spec.md` | Qué cambia y por qué | diseño de producto aprobado |
| `roadmap.md` | En qué fases y orden | spec aprobada |
| `task.md` | Qué unidad concreta se ejecuta y verifica | roadmap |
| `prompts/*.md` | Cómo ejecuta la unidad un subagente o workflow | task |

La secuencia es estricta: diseño → spec aprobada → roadmap → tasks → prompts.
Los prompts son unidades ejecutables; no sustituyen la spec ni permiten saltar
eslabones.

---

## 3. Estructura de una feature

Cada feature vive en `docs/spec/<F-nombre>/`:

```text
docs/spec/<F-nombre>/
  spec.md
  roadmap.md
  tasks/
    task-1-<slug>/
      task.md
      prompts/
        prompt-1.md
```

Convenciones:

- Feature: prefijo `F-` y slug kebab-case, por ejemplo `F-cluster-lifecycle`.
- Task: `task-N-slug`, numerada dentro de la feature.
- Prompt: `prompt-N.md`, numerado dentro de la task.
- Las plantillas canónicas viven en `docs/spec/_templates/`.
- Una feature nueva se registra en `INVENTORY.md` en el mismo cambio en que
  nace su carpeta.

---

## 4. Estados y sincronización

### 4.1 Estados canónicos

| Estado | Significado |
|--------|-------------|
| ⬜ | pendiente de spec o de trabajo |
| 📝 | spec en revisión |
| ✅ | spec aprobada, todavía no implementada |
| 🔨 | en implementación |
| ✔️ | hecho y verificado |

`spec.md`, `roadmap.md` y cada `task.md` llevan el estado en el encabezado.

Al cambiar un estado se actualizan **en el mismo cambio**:

1. el artefacto afectado;
2. la fila correspondiente de `INVENTORY.md`;
3. la issue o sub-issue de GitHub;
4. los campos del GitHub Project descritos en
   [`docs/sdd/github-project.md`](docs/sdd/github-project.md).

Una task solo pasa a ✔️ cuando sus criterios están implementados y verificados.
Una feature solo pasa a ✔️ cuando todas sus tasks están en ✔️ y la
sincronización externa ha sido comprobada.

### 4.2 GitHub es una proyección obligatoria

Los ficheros del repositorio son la fuente de verdad interna. Las issues,
sub-issues y el Project V2 son la vista operativa externa. Una vista externa
desactualizada no es “parcial”: comunica un estado falso.

| Artefacto | GitHub |
|-----------|--------|
| `spec.md` | issue padre `F-nombre — descripción` |
| `task.md` | sub-issue `F-nombre / task-N-slug — descripción` |
| estado SDD | campo `Spec` del Project |
| ejecución | campo `Status` + issue abierta/cerrada |
| roadmap | fechas, dependencias y fase del Project |

Correspondencia mínima:

| Estado SDD | Issue | `Spec` | `Status` |
|------------|-------|--------|----------|
| ✅ | abierta | Aprobada | Todo |
| 🔨 | abierta | Implementando | In Progress |
| ✔️ | cerrada | Hecho | Done |

No se da por supuesto que cerrar una issue actualice `Status`; se verifica.
Las sub-issues no se cierran automáticamente con la padre ni al revés.

La configuración e identificadores del Project son específicos de Argus y
viven en `docs/sdd/github-project.md`. Mientras ese documento mantenga valores
pendientes, ninguna feature puede cerrarse como ✔️.

---

## 5. `INVENTORY.md` es el índice único

`INVENTORY.md` enumera todas las features, su estado, su spec y su reflejo en
GitHub. El código heredado sin cadena SDD se registra como **pendiente de spec
retroactiva**: que una capacidad exista no demuestra que su contrato, riesgos y
criterios estén reconstruidos ni verificados.

No se crean índices alternativos de features.

---

## 6. Ciclo de calidad obligatorio

Ninguna feature se cierra sin completar, en este orden:

| # | Etapa | Objetivo |
|---|-------|----------|
| 1 | **Implementar** | cumplir la spec |
| 2 | **Atacar** | intentar romper garantías e invariantes |
| 3 | **Revisar** | coherencia, mantenibilidad, duplicación y deuda |
| 4 | **Medir** | comprobar cobertura y métricas acordadas |
| 5 | **Verificar** | ejecutar build, tests y escenarios reales |

La etapa **Atacar** no se sustituye por code review. En Argus debe buscar, como
mínimo:

- bypass de autenticación, RBAC o aislamiento cluster/namespace;
- operaciones destructivas sin confirmación;
- fuga de kubeconfigs, tokens, claves o datos de auditoría;
- confusión entre clústeres por caché, eventos o estado compartido;
- abuso del terminal, herramientas de IA, proxy o agentes;
- degradación insegura cuando Kafka, OIDC, PostgreSQL o un agente fallan;
- contratos REST, WebSocket, SSE, gRPC, OpenAPI o protobuf desincronizados.

No se rebaja un umbral de cobertura o una regla de seguridad para hacer pasar
CI. Cualquier cambio de umbral exige justificación escrita dentro de la spec.

---

## 7. Cambios de datos y contratos

Las migraciones siguen disciplina **expand/contract**:

1. añadir de forma compatible;
2. desplegar lectores/escritores compatibles;
3. rellenar o migrar datos;
4. retirar lo antiguo en una release posterior.

Nunca se renombra, elimina o cambia de tipo una columna en caliente sin una
secuencia compatible con rollback.

Al cambiar APIs o protocolos se actualizan en la misma task:

- implementación;
- OpenAPI;
- protobuf/gRPC si aplica;
- clientes frontend/CLI/agente;
- tests y documentación.

El código generado no se edita a mano.

---

## 8. Commits y alcance

Formato Conventional Commits:

```text
<type>(<scope>): <descripción>
```

Tipos: `feat`, `fix`, `docs`, `refactor`, `test`, `build`, `ci`, `chore`.

Una ruptura de API pública requiere `feat!` o `fix!`, nota
`BREAKING CHANGE:`, ADR o decisión de producto actualizada y versión major.

No se mezclan cambios fuera del scope de la task. Una PR debe poder explicarse
mediante su cadena prompt → task → roadmap → spec.

---

## 9. Layout de Argus

| Ruta | Responsabilidad |
|------|-----------------|
| `backend/` | API y servicios Go |
| `frontend/` | aplicación Next.js |
| `agent/` | agente gRPC desplegado en clústeres |
| `cli/` | CLI de Argus |
| `proto/` | contratos protobuf |
| `deploy/` | Docker, Helm y despliegue |
| `docs/product/` | diseño maestro del producto |
| `docs/spec/` | features SDD |
| `docs/sdd/` | operación y sincronización del método |
| `docs/agents/` | contexto técnico auxiliar, no reglas canónicas |

Las convenciones técnicas detalladas se conservan en
`docs/agents/legacy-claude-context.md` y en la documentación de arquitectura.
Si difieren del código, se corrigen como parte de una spec; no se perpetúan por
costumbre.

---

## 10. Cierre de una sesión

Antes de terminar trabajo:

- estados de artefactos e `INVENTORY.md` coinciden;
- issues, sub-issues y Project reflejan el mismo estado;
- enlaces de derivación son válidos;
- build, lint, tests y cobertura relevantes fueron ejecutados;
- la fase de ataque dejó evidencia de qué se intentó romper;
- los pendientes de verificación viva están escritos, no implícitos;
- no quedan secretos, artefactos generados o cambios fuera de scope.

La trazabilidad completa no es documentación decorativa: es parte del producto.
