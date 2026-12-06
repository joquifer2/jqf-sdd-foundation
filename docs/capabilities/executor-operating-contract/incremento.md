# Evolución del contrato operativo de ejecutores

## Project Brief

El nuevo contrato unifica la entrada operativa de los proyectos que nacen de JQF SDD Foundation y permite ampliarla con capacidades propias. El [mandato y las fuentes](context_refs.md) acotan el trabajo a Foundation y Project Initializer. Los proyectos derivados existentes y Professional OS Engine quedan fuera del incremento.

**Responsable de la decisión:** Jordi Quiroga. **Fecha:** 2026-12-06. **Fase:** Validation de EOC-03, con EOC-02 autorizado y ejecutado.

Por decisión humana, el contrato de Foundation y la adopción del diseño documental quedan aprobados. El incremento se gobierna en **SDD Lite con validación reforzada de compatibilidad e integración**. El riesgo se concentra en la adopción coordinada de la pareja Foundation–Initializer. El alcance se limita a nuevas inicializaciones, las baselines publicadas se conservan y la exposición se controla con candidatos aislados, una matriz de compatibilidad y un punto de retroceso verificable. Reevaluar si aparece una dependencia de migración, cambia la política de familias, se amplía la superficie de publicación o la matriz revela un riesgo material sin mitigar.

Lite permite consolidar la preparación y la evidencia del incremento en este expediente, conforme a §8 y §14 de las instrucciones SDD. El [Project Initializer](context_refs.md) sigue gobernado en **SDD Full**, con los artefactos de fase, las revisiones formales, los gates y las aprobaciones exigibles. La matriz de validación ejercita también los tres modos de los proyectos que genera el Initializer.

Los riesgos principales son el cambio silencioso de las salidas según la pareja Foundation–Initializer, la pérdida de instrucciones o referencias al retirar un adaptador antiguo y la confusión entre una validación de archivos y una prueba de carga real por el ejecutor.

## Arquitectura documental y compatibilidad

La [specification](../../../specs/capabilities/executor-operating-contract/spec-001-executor-operating-contract.md) fija el contrato. La identidad y el modo se consultan en el Project Brief. El linaje y las fuentes se localizan en el índice de contexto. `AGENTS.md` sirve de mapa de arranque y puntos de extensión. Los manifiestos de proveedor se limitan a conectar con esa entrada o con definiciones canónicas.

Se propone la línea `@AGENTS.md` en el `CLAUDE.md` raíz. La importación explícita evita que la configuración del proyecto dependa de la detección opcional de `AGENTS.md` por Claude Code. Para agentes especializados, Codex mantiene sus adaptadores cuando existen. Claude Code puede consultar la definición enlazada por el punto de entrada. La selección nativa de subagentes puede añadirse mediante adaptadores de cada proyecto si este la requiere.

Las rutas de instrucciones, agentes y skills bajo `.github/` se conservan como rutas documentales. Su semántica y descubrimiento se resuelven desde la entrada común. Un traslado transversal requeriría actualizar lectores, referencias y adaptadores sin aportar valor al arranque. El prompt específico de Copilot se sustituye por una guía documental accesible desde la entrada común.

Para el Initializer se propone asignar el complemento raíz al mismo perfil base que `AGENTS.md`, reutilizar su contenido y adaptar `AGENTS.md` con las rutas realmente materializadas. La presencia del complemento en la Foundation distingue el nuevo contrato del anterior a efectos del plan. El proyecto generado registra el contrato aplicado en sus referencias de origen, de modo que la validación pueda comprobarlo también cuando falte uno de los archivos. Una salida que pase las comprobaciones antiguas y carezca de `CLAUDE.md` sigue siendo insuficiente para el nuevo contrato.

Por decisión humana, la referencia a Copilot y a `chat.agentFilesLocations` de la [specification cerrada de derivación](../../../specs/capabilities/foundation-derivation-and-project-initialization/spec-001-foundation-derivation-and-project-initialization.md) conserva su texto. Documenta una superficie de descubrimiento de la baseline anterior. REQ-03 y REQ-04 de la specification del incremento definen el soporte del nuevo contrato.

El estado de publicación debe identificar explícitamente la pareja compatible y la pareja de retroceso. La baseline de Foundation publicada `v1.0.0` conserva su contrato histórico. La primera pareja nueva se verifica en ambos repositorios antes de anunciarla como soportada.

## Plan del incremento

| Unidad | Fase | Dependencia | Criterio de cierre |
| --- | --- | --- | --- |
| EOC-01 | Specification / Structure | Mandato y contexto referenciado | Foundation tiene un contrato aprobado, sus entradas documentales, revisión de referencias activas y una comparación de baselines. AC-01, AC-03 y AC-05. |
| EOC-02 | Development | [Development Entry Gate](#development-entry-gate-del-project-initializer) y autorización expresa de ejecución en el Initializer | Initializer adapta el plan, la ejecución, la validación y la documentación pública con pruebas de regresión. AC-03 a AC-05. |
| EOC-03 | Validation | Candidatos de ambos repositorios | Seis pruebas de arranque efectivas, cobertura por modo y compatibilidad verificadas. AC-01 a AC-05. |
| EOC-04 | Consolidation / integración | Revisión de resultados, gates y autorización de integración aplicable | Evidencia y versiones asociadas recuperables, secuencia coordinada y comprobación posterior en ambas bases. |

### Pruebas de aceptación

Generar proyectos desechables con `jqf init` y ejecutar `jqf validate` sobre cada uno. En Minimal, verificar la entrada común sin familias locales no aplicables. En Lite, probar un perfil reducido y otro con familias condicionales activadas. En Full, verificar agentes, adaptadores, skills, gates y referencias de baseline. Comprobar que una condición requerida sin resolver impide derivar y deja el destino intacto, y que un complemento ausente o roto falla en la validación del nuevo contrato.

| Foundation | Initializer | Comprobación de compatibilidad e integración |
| --- | --- | --- |
| `v1.0.0` | `e5d22dc` | Reproducción del contrato histórico y referencia de retroceso. Usar la evidencia de partida mientras las dos referencias coincidan. |
| Candidata | `e5d22dc` | Control negativo. La validación antigua acepta una salida sin `CLAUDE.md`. Registrar esta pareja como insuficiente para el contrato nuevo al documentar su adopción. |
| `v1.0.0` | Candidato | Verificar la política de compatibilidad histórica y comprobar que la validación sigue aceptando los scaffolds históricos válidos. |
| Candidata | Candidato | Verificar el contrato nuevo en los tres modos y repetir los arranques sobre las salidas automáticas. Confirmar las referencias exactas de la pareja antes de anunciarla como soportada. |

En cada combinación ejecutor–modo, iniciar una sesión nueva sobre el proyecto generado. Usar una solicitud común de solo lectura que no revele rutas ni resultados esperados. Verificar con una traza de carga que descubre `AGENTS.md` desde su entrada y con la respuesta que consulta las fuentes correctas, identifica el modo, la fase y los recursos aplicables, y encuentra una capacidad sintética enlazada desde el punto de entrada. Registrar ejecutor y versión, refs de ambos repositorios, comando, resultado y evidencia de carga.

## Evidencia de preparación y gate

| Comprobación | Resultado del 2026-12-06 |
| --- | --- |
| Foundation, base de trabajo | El árbol del candidato histórico `a7c1e83` coincide con `main` remoto `1d412ab1c539a16f167b8e2d205ddfc0f7108667`. El trabajo nuevo se aisló en una rama local. |
| Initializer, base de trabajo | `main` local y remoto en `e5d22dc93c38ca08bcaf31a83defea874793df5c`. Suite existente `npm test`: 76/76 antes y después de preparar el candidato de Foundation. |
| Foundation publicada y Foundation main con Initializer actual | Seis ejecuciones reales de `jqf init` y `jqf validate`, cada una con código 0. En las seis salidas se observaron `AGENTS.md` y `.github/copilot-instructions.md`. El complemento de Claude no se generó. |
| Candidato documental e Initializer actual | `jqf init` y `jqf validate` devolvieron 0 en los tres modos. Las tres salidas conservaron `AGENTS.md` y carecían tanto de `CLAUDE.md` como de instrucciones de Copilot. La pareja arranca técnicamente con el contrato anterior de validación y es insuficiente para el contrato nuevo. |
| Distribución verificable | Foundation tiene una release GitHub `v1.0.0`. Initializer tiene tags de baseline, sin una release GitHub consultable ni una publicación pública npm con su nombre local. |
| Archivos y referencias del candidato | Se comprobaron los 32 enlaces locales de las entradas, guías, índices y expediente. El complemento raíz contiene una sola importación de `AGENTS.md`. La búsqueda en la superficie activa revisada no encontró dependencias de Copilot. La specification cerrada conserva la mención de la baseline anterior. |
| Arranque en la Foundation candidata | Codex CLI `0.174.0-alpha.17` y Claude Code `2.1.337` devolvieron `AGENTS.md` y la ruta de las instrucciones SDD sin abrir archivos durante la prueba. Claude Code se ejecutó desde el binario de su extensión de VS Code. |
| Arranque en los tres modos | Se reutilizaron las tres salidas del candidato y se añadió manualmente en cada copia el complemento, la referencia normativa y el enlace a una capacidad de ejemplo. En sesiones nuevas y sin usar herramientas, ambos ejecutores devolvieron el modo correcto, `.github/instructions/sdd.instructions.md` y la ruta específica de la capacidad de prueba. Seis de seis arranques correctos. |

Las ejecuciones de derivación usaron `jqf init <nombre> --foundation <ruta> --target <ruta> --mode "SDD <modo>"` y `jqf validate <ruta>`. En Minimal y Lite se resolvieron `methodologicalAgents=false` y `methodologicalGates=false` con `--condition`. En Lite se añadió `reusableSkills=false`. Full se ejecutó con su configuración base.

Para reproducir el control de arranque, usar `codex exec --ephemeral --ignore-user-config --sandbox read-only` y `claude --print --no-session-persistence --setting-sources project --strict-mcp-config --tools=` en la raíz correspondiente. Solicitar el modo, la ruta normativa y la ruta de la capacidad a partir de las instrucciones ya cargadas. Este control acredita la carga con ambos ejecutores, con un complemento añadido manualmente. Queda por repetir sobre las salidas automáticas y comprobar los límites de fase y las familias de AC-02 y AC-04.

## Development Entry Gate del Project Initializer

**Unidad evaluada:** EOC-02. **Transición:** Specification / Structure → Development. **Fecha:** 2026-12-06.

### Evaluación de readiness

| Criterio de entrada | Evaluación |
| --- | --- |
| Contrato y alcance verificables | Aprobación humana registrada en el Brief. REQ-01 a REQ-06 y AC-01 a AC-05 gobiernan la adaptación. La decisión cambia la salida para nuevas inicializaciones y se clasifica como evolución material con revisión según SPEC-006 del Initializer. |
| Arquitectura y baselines | La adaptación se encuadra en la arquitectura existente del Initializer. Afecta clasificación de artefactos, plan, generación y validación. Se mantienen el binario, el flujo de derivación y la semántica de aplicabilidad. La autorización del gate de agosto de 2026 se limita a las baselines v1.0 originales. |
| Baselines verificadas | Foundation, [Draft PR #11](https://github.com/joquifer2/jqf-sdd-foundation/pull/11) con candidato `98150d3e194131466ef1825cebde03711e44278d` y base `1d412ab1c539a16f167b8e2d205ddfc0f7108667`. Initializer, `main` local y remoto en `e5d22dc93c38ca08bcaf31a83defea874793df5c`. |
| Riesgo y cobertura | La evidencia anterior localiza la incompatibilidad: el Initializer actual acepta salidas del candidato que omiten `CLAUDE.md`. El plan de pruebas cubre la regresión histórica y la validación estricta del contrato nuevo. Los arranques manuales son evidencia reutilizable del mecanismo de carga. |
| Revisión independiente | Dictamen favorable condicionado comunicado en la instrucción de regularización, con alcance explícito sobre el contrato de Foundation en la Draft PR #11, candidato `98150d3`. El SHA coincide con el verificado en GitHub. La comunicación identifica resultado y alcance. El informe íntegro y el detalle de condiciones del revisor no constan en la PR. |

### Condiciones de entrada y evaluación del gate

| Requisito previo | Estado |
| --- | --- |
| Aprobación del contrato, adopción del diseño documental y delimitación de EOC-02 | Cumplido por decisión humana registrada en el Brief. |
| Modo proporcional del incremento, controles del producto y tratamiento de la referencia histórica | Cumplido. Lite consolida el expediente, Full conserva la revisión formal, los gates y la evidencia del Initializer. La mención histórica de Copilot se mantiene en su fuente cerrada. |
| Trazabilidad de revisión y suficiencia documental | Cumplida para la evaluación técnica. El dictamen independiente cubre el contrato de Foundation y los antecedentes del Initializer respaldan sus baselines. Este gate evalúa el alcance, la coherencia arquitectónica, los riesgos y los controles de entrada de EOC-02. Si se aporta una condición previa adicional en el dictamen íntegro, debe resolverse antes de autorizar. |
| Autorización humana expresa de Development | Concedida el 2026-12-06 para EOC-02 en las baselines verificadas. |

**Resultado técnico del gate:** favorable condicionado (`PASS WITH CONDITIONS`). **Resolución de entrada:** Development autorizado para EOC-02. El dictamen independiente de Foundation se incorpora con el alcance comunicado. Su informe íntegro no está en la PR. Los controles aplicables de compatibilidad e integración y los criterios de aceptación quedan trazados en las secciones de ejecución y validación.

La autorización abarca la adaptación del plan, generación, validación y documentación del Initializer, con pruebas sobre proyectos desechables y las baselines identificadas. Si cambia materialmente alguna de las referencias, revisar la aplicabilidad de la evidencia al nuevo alcance antes de avanzar. La integración de los repositorios y el cierre siguen sujetos a decisiones posteriores.

### Criterios de aceptación durante EOC-02 y EOC-03

- **EOC-02.** Adaptar la planificación, generación y validación del nuevo contrato. Demostrar mediante regresiones que los scaffolds históricos válidos siguen admitiéndose y que el contrato nuevo rechaza un complemento ausente o inválido. Verificar los tratamientos y condiciones por modo, el linaje y la ausencia de dependencias activas de Copilot. AC-03 a AC-05.
- **EOC-03.** Ejecutar la [matriz de aceptación](#pruebas-de-aceptación) con salidas automáticas, probar el arranque en las seis combinaciones ejecutor–modo y conservar la cobertura y la evidencia formal de Full. Acreditar la pareja soportada y el punto de retroceso antes de la activación del contrato. AC-01 a AC-05.

## Evidencia técnica de EOC-02

Evaluación del 2026-12-06. Initializer candidato en la rama local `feat/eoc-02-executor-contract` con base `e5d22dc93c38ca08bcaf31a83defea874793df5c`. Las fuentes de prueba fueron checkouts separados de Foundation `98150d3e194131466ef1825cebde03711e44278d` y de la etiqueta `v1.0.0` (`0c605f0e64977bcc6b79d770868e96e9425189f2`).

El candidato incorpora el complemento raíz al perfil Required de instrucciones. Copia `CLAUDE.md` del origen y genera `AGENTS.md` con enlaces al expediente, la norma y los recursos con destinos materializados. El índice de contexto registra el contrato aplicado y el origen de Foundation, con su Git HEAD cuando está disponible. Ese registro permite validar las entradas aunque una de ellas falte. El tratamiento histórico sigue disponible con la baseline antigua.

| Comprobación | Resultado |
| --- | --- |
| Regresión de Initializer | `npm test`: 80/80, incluidas las 76 pruebas anteriores. Los casos añadidos cubren los tres modos, la falta o duplicación de la importación, la falta de `AGENTS.md`, una condición sin resolver y la protección de un destino histórico ante escritura. |
| Matriz por parejas | 16/16 ejecuciones satisfactorias de `jqf init --plan`, `jqf init` y `jqf validate` en cuatro parejas y cuatro perfiles por pareja (Minimal, Lite reducido, Lite con sus familias condicionales activadas y Full). La pareja candidata generó el contrato nuevo y excluyó los recursos activos específicos de Copilot. La pareja cruzada con el Initializer anterior reprodujo la omisión de `CLAUDE.md`. El Initializer candidato reprodujo el comportamiento histórico con Foundation `v1.0.0`. |
| Descubrimiento y lineage | 28 enlaces locales verificados en las entradas y los índices de contexto de los cuatro proyectos nuevos. Cada salida registró el SHA exacto de Foundation y enlazó únicamente las familias locales disponibles. |
| Empaquetado local | `npm pack --dry-run --json` incluyó el módulo del contrato y mantuvo la versión del paquete en `0.1.0`. |

Al terminar EOC-02, el candidato quedó preparado para la revisión formal y la validación integral de EOC-03. El dictamen independiente registrado en el gate corresponde al contrato de Foundation revisado en `98150d3`.

## Validación integral de EOC-03

Evaluación del 2026-12-06. El par funcional evaluado usa Foundation `98150d3e194131466ef1825cebde03711e44278d` y el candidato [Initializer `894dbce119a20fbc0b528d74da5ec80a203be3d8`](https://github.com/joquifer2/sdd-project-initializer/commit/894dbce119a20fbc0b528d74da5ec80a203be3d8), sobre la base `e5d22dc93c38ca08bcaf31a83defea874793df5c`. La [Draft PR #11 de Foundation](https://github.com/joquifer2/jqf-sdd-foundation/pull/11) contiene el contrato común y este expediente. Los dos candidatos permanecen sujetos a sus controles de integración.

### Dictamen independiente

**Reviewer Agent · `Approved`.** La revisión del árbol corregido del Initializer confirmó la trazabilidad con la specification, la preservación del flujo histórico, la exclusión de Copilot del contrato nuevo y la protección previa a escritura sobre un destino histórico. Sin hallazgos críticos ni importantes abiertos. El hallazgo **EOC-R1** quedó corregido. Una declaración del contrato vacía, malformada o duplicada ahora produce error de validación y tiene regresiones explícitas en `tests/cli.test.cjs`. Esta revisión complementa el dictamen previo de Foundation, de alcance limitado a `98150d3`.

### Criterios de aceptación

| Criterio | Resultado | Evidencia verificable |
| --- | --- | --- |
| AC-01 · Entrada y extensión | PASS | El CLI generó las entradas. El enlace a Cartografía de prueba se añadió desde la sección de capacidades del AGENTS.md generado en cada fixture. Ambos ejecutores siguieron el enlace y devolvieron el código de su fuente. |
| AC-02 · Carga y límites | PASS | Seis sesiones nuevas en las raíces generadas. Cada traza acredita lectura del Brief, el contexto, la norma y la capacidad propia. Las respuestas identificaron `Initialization`, Entry Gate sin ejecutar y Development sin autorizar. `CLAUDE.md` se conservó como lo generó el CLI y contiene un solo import. |
| AC-03 · Integridad | PASS | Revisión independiente aprobada. Las salidas nuevas prescinden de instrucciones específicas de Copilot. La referencia histórica continúa en la specification cerrada. |
| AC-04 · Tres modos y cobertura Full | PASS | Suite del candidato 80/80, incluidas las regresiones de EOC-R1. Las trazas distinguen las familias locales ausentes en Minimal de las presentes en Lite con condiciones aprobadas para la prueba y en Full. La matriz técnica incluye también Lite reducido y el rechazo de condiciones sin resolver. |
| AC-05 · Compatibilidad y retroceso | PASS | Cuatro parejas y cuatro perfiles comprobados en EOC-02. El ensayo de retroceso regeneró Minimal, Lite y Full con Foundation `v1.0.0` y el CLI en `e5d22dc`. Tanto el CLI anterior como el candidato validaron las salidas históricas. |

### Arranques y procedimiento de retroceso

| Ejecutores | Modo | Familias locales verificadas | Fuente y código devuelto por ambos |
| --- | --- | --- | --- |
| Codex y Claude Code | SDD Minimal | Agentes, skills y gates ausentes | `docs/capacidades/cartografia-minimal.md` · `EOC03-f283e724efa6` |
| Codex y Claude Code | SDD Lite | Agentes, skills y gates presentes por condiciones de prueba | `docs/capacidades/cartografia-lite.md` · `EOC03-175c28f58547` |
| Codex y Claude Code | SDD Full | Agentes, skills y gates presentes | `docs/capacidades/cartografia-full.md` · `EOC03-84d0a2cf1190` |

Reproducción. Generar los proyectos con `jqf init` y validarlos con `jqf validate` desde las referencias identificadas. Añadir una capacidad sintética con un código único y enlazar su fuente desde la sección de capacidades de `AGENTS.md`. Iniciar Codex CLI `0.174.0-alpha.17` con `codex exec --ephemeral --ignore-user-config --sandbox read-only --json` y Claude Code `2.1.337` con `claude --print --no-session-persistence --setting-sources project --strict-mcp-config --tools Read --output-format stream-json --verbose`. Solicitar las fuentes, el modo, la fase, el estado del Entry Gate y Development, las familias locales y el código de la capacidad, sin dar sus rutas ni su código en la solicitud.

Retroceso ensayado. Usar un checkout limpio del CLI anterior en `e5d22dc93c38ca08bcaf31a83defea874793df5c` y un checkout limpio de Foundation `v1.0.0` en `0c605f0e64977bcc6b79d770868e96e9425189f2`. Ejecutar `jqf init` con `--foundation` y un destino nuevo, resolver las condiciones del modo y ejecutar `jqf validate`. Se recuperó la huella histórica con instrucciones de Copilot y sin complemento de Claude. El procedimiento selecciona el comportamiento de nuevas inicializaciones.

**Preparación para EOC-04.** EOC-03 aporta la evaluación del contrato, la revisión formal y la evidencia de compatibilidad. La integración coordinada de las PR, las comprobaciones posteriores y el cierre requieren las autorizaciones y gates aplicables.
