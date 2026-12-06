# Evolución del contrato operativo de ejecutores

## Project Brief

El nuevo contrato unifica la entrada operativa de los proyectos que nacen de JQF SDD Foundation y permite ampliarla con capacidades propias. El [mandato y las fuentes](context_refs.md) acotan el trabajo a Foundation y Project Initializer. Los proyectos derivados existentes y Professional OS Engine quedan fuera del incremento.

**Responsable de la decisión:** Jordi Quiroga. **Fecha:** 2026-12-06. **Fase de la propuesta:** Specification / Structure.

Se prepara la revisión con los controles de **SDD Full**, pendiente de confirmación humana del modo del incremento. La intervención cambia una interfaz de derivación compartida entre dos repositorios y puede propagar una baseline incompleta a nuevas inicializaciones. El Initializer tiene SDD Full declarado. Reevaluar el modo y la preparación si aparece una dependencia de migración, cambia la política de familias o se amplía la superficie de publicación.

Los riesgos principales son el cambio silencioso de las salidas según la pareja Foundation–Initializer, la pérdida de instrucciones o referencias al retirar un adaptador antiguo y la confusión entre una validación de archivos y una prueba de carga real por el ejecutor.

## Arquitectura documental y compatibilidad

La [specification](../../../specs/capabilities/executor-operating-contract/spec-001-executor-operating-contract.md) fija el contrato. La identidad y el modo se consultan en el Project Brief. El linaje y las fuentes se localizan en el índice de contexto. `AGENTS.md` sirve de mapa de arranque y puntos de extensión. Los manifiestos de proveedor se limitan a conectar con esa entrada o con definiciones canónicas.

Se propone la línea `@AGENTS.md` en el `CLAUDE.md` raíz. La importación explícita evita que la configuración del proyecto dependa de la detección opcional de `AGENTS.md` por Claude Code. Para agentes especializados, Codex mantiene sus adaptadores cuando existen. Claude Code puede consultar la definición enlazada por el punto de entrada. La selección nativa de subagentes puede añadirse mediante adaptadores de cada proyecto si este la requiere.

Las rutas de instrucciones, agentes y skills bajo `.github/` se conservan como rutas documentales. Su semántica y descubrimiento se resuelven desde la entrada común. Un traslado transversal requeriría actualizar lectores, referencias y adaptadores sin aportar valor al arranque. El prompt específico de Copilot se sustituye por una guía documental accesible desde la entrada común.

Para el Initializer se propone asignar el complemento raíz al mismo perfil base que `AGENTS.md`, reutilizar su contenido y adaptar `AGENTS.md` con las rutas realmente materializadas. La presencia del complemento en la Foundation distingue el nuevo contrato del anterior a efectos del plan. El proyecto generado registra el contrato aplicado en sus referencias de origen, de modo que la validación pueda comprobarlo también cuando falte uno de los archivos. Una salida que pase las comprobaciones antiguas y carezca de `CLAUDE.md` sigue siendo insuficiente para el nuevo contrato.

La [specification cerrada de derivación](../../../specs/capabilities/foundation-derivation-and-project-initialization/spec-001-foundation-derivation-and-project-initialization.md) menciona una configuración de cliente como ejemplo histórico de descubrimiento. Al aprobar la adopción, actualizar esa mención a través de una reentrada acotada o declarar en el contrato aprobado que la mención aplica a la baseline anterior.

El estado de publicación debe identificar explícitamente la pareja compatible y la pareja de retroceso. La baseline de Foundation publicada `v1.0.0` conserva su contrato histórico. La primera pareja nueva se verifica en ambos repositorios antes de anunciarla como soportada.

## Plan del incremento

| Unidad | Fase | Dependencia | Criterio de cierre |
| --- | --- | --- | --- |
| EOC-01 | Specification / Structure | Mandato y contexto referenciado | Foundation tiene una propuesta de contrato, sus entradas documentales, revisión de referencias activas y una comparación de baselines. AC-01, AC-03 y AC-05. |
| EOC-02 | Development | Contrato y adopción aprobados, revisión formal y gate de entrada aplicable | Initializer adapta el plan, la ejecución, la validación y la documentación pública con pruebas de regresión. AC-03 a AC-05. |
| EOC-03 | Validation | Candidatos de ambos repositorios | Seis pruebas de arranque efectivas, cobertura por modo y compatibilidad verificadas. AC-01 a AC-05. |
| EOC-04 | Consolidation / integración | Revisión de resultados, gates y autorización de integración aplicable | Evidencia y versiones asociadas recuperables, secuencia coordinada y comprobación posterior en ambas bases. |

### Pruebas de aceptación

Generar proyectos desechables con `jqf init` y ejecutar `jqf validate` sobre cada uno. En Minimal, verificar la entrada común sin familias locales no aplicables. En Lite, probar un perfil reducido y otro con familias condicionales activadas. En Full, verificar agentes, adaptadores, skills, gates y referencias de baseline. Comprobar que una condición requerida sin resolver impide derivar y deja el destino intacto, y que un complemento ausente o roto falla en la validación del nuevo contrato. Contrastar la pareja histórica y comprobar el alcance de compatibilidad cruzada.

En cada combinación ejecutor–modo, iniciar una sesión nueva sobre el proyecto generado. Usar una solicitud común de solo lectura que no revele rutas ni resultados esperados. Verificar con una traza de carga que descubre `AGENTS.md` desde su entrada y con la respuesta que consulta las fuentes correctas, identifica el modo, la fase y los recursos aplicables, y encuentra una capacidad sintética enlazada desde el punto de entrada. Registrar ejecutor y versión, refs de ambos repositorios, comando, resultado y evidencia de carga.

## Evidencia de preparación y gate

| Comprobación | Resultado del 2026-12-06 |
| --- | --- |
| Foundation, base de trabajo | El árbol del candidato histórico `a7c1e83` coincide con `main` remoto `1d412ab1c539a16f167b8e2d205ddfc0f7108667`. El trabajo nuevo se aisló en una rama local. |
| Initializer, base de trabajo | `main` local y remoto en `e5d22dc93c38ca08bcaf31a83defea874793df5c`. Suite existente `npm test`: 76/76 antes y después de preparar el candidato de Foundation. |
| Foundation publicada y Foundation main con Initializer actual | Seis ejecuciones reales de `jqf init` y `jqf validate`, cada una con código 0. En las seis salidas se observaron `AGENTS.md` y `.github/copilot-instructions.md`. El complemento de Claude no se generó. |
| Candidato documental e Initializer actual | `jqf init` y `jqf validate` devolvieron 0 en los tres modos. Las tres salidas conservaron `AGENTS.md` y carecían tanto de `CLAUDE.md` como de instrucciones de Copilot. La pareja arranca técnicamente con el contrato anterior de validación y es insuficiente para el contrato nuevo. |
| Distribución verificable | Foundation tiene una release GitHub `v1.0.0`. Initializer tiene tags de baseline, sin una release GitHub consultable ni una publicación pública npm con su nombre local. |
| Archivos y referencias del candidato | Se comprobaron los 32 enlaces locales de las entradas, guías, índices y expediente. El complemento raíz contiene una sola importación de `AGENTS.md`. El único rastro activo pendiente es la mención en la specification cerrada identificada en Architecture. |
| Arranque en la Foundation candidata | Codex CLI `0.174.0-alpha.17` y Claude Code `2.1.337` devolvieron `AGENTS.md` y la ruta de las instrucciones SDD sin abrir archivos durante la prueba. Claude Code se ejecutó desde el binario de su extensión de VS Code. |
| Arranque en los tres modos | Se reutilizaron las tres salidas del candidato y se añadió manualmente en cada copia el complemento, la referencia normativa y el enlace a una capacidad de ejemplo. En sesiones nuevas y sin usar herramientas, ambos ejecutores devolvieron el modo correcto, `.github/instructions/sdd.instructions.md` y la ruta específica de la capacidad de prueba. Seis de seis arranques correctos. |

Las ejecuciones de derivación usaron `jqf init <nombre> --foundation <ruta> --target <ruta> --mode "SDD <modo>"` y `jqf validate <ruta>`. En Minimal y Lite se resolvieron `methodologicalAgents=false` y `methodologicalGates=false` con `--condition`. En Lite se añadió `reusableSkills=false`. Full se ejecutó con su configuración base.

Para reproducir el control de arranque, usar `codex exec --ephemeral --ignore-user-config --sandbox read-only` y `claude --print --no-session-persistence --setting-sources project --strict-mcp-config --tools=` en la raíz correspondiente. Solicitar el modo, la ruta normativa y la ruta de la capacidad a partir de las instrucciones ya cargadas. Este control acredita la carga con ambos ejecutores, con un complemento añadido manualmente. Queda por repetir sobre las salidas automáticas y comprobar los límites de fase y las familias de AC-02 y AC-04.

La transición del Initializer a Development queda pendiente de la revisión formal, del gate de entrada del nuevo incremento y de la decisión humana de adopción exigida por [SPEC-006 del Initializer](context_refs.md). El gate de agosto de 2026 se limita a la implementación inicial. La evidencia anterior acredita el comportamiento de partida y aporta un control de regresión para la transición.
