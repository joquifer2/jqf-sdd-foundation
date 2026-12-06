# SPEC-001 — Contrato operativo de ejecutores

**Estado:** contrato aprobado por decisión humana registrada en el [Project Brief](../../../docs/capabilities/executor-operating-contract/incremento.md#project-brief).

## Contrato

- **REQ-01.** Cada proyecto nuevo inicializado bajo este contrato ofrece un `AGENTS.md` en la raíz como entrada común. Desde ahí se puede localizar su Project Brief, su índice de contexto, las instrucciones SDD aplicables y los mecanismos metodológicos disponibles. Cada artefacto conserva la responsabilidad definida en [SDD Instructions](../../../.github/instructions/sdd.instructions.md#142-responsabilidad-semántica-de-los-artefactos).
- **REQ-02.** El punto de entrada permite que el proyecto enlace sus propios agentes, capacidades e instrucciones de trabajo. Una definición o capacidad mantiene su fuente responsable en el proyecto. El catálogo de la Foundation solo describe sus agentes metodológicos.
- **REQ-03.** Los ejecutores soportados para este contrato son Codex y Claude Code. `CLAUDE.md` complementa la entrada común con la carga de `AGENTS.md` y, si el proyecto lo necesita, ajustes propios de Claude Code. La normativa y las definiciones canónicas se consumen por referencia, con independencia del ejecutor.
- **REQ-04.** Los traslados o adaptaciones documentales preservan la precedencia SDD y la trazabilidad con rutas y baselines vigentes. La documentación y las salidas activas del nuevo contrato prescinden de instrucciones, configuraciones, plantillas y pasos específicos de Copilot.
- **REQ-05.** El Initializer aplica el contrato en Minimal, Lite y Full y mantiene las reglas de aplicabilidad de cada familia. Las referencias locales apuntan a material realmente disponible. La identidad y el lineage corresponden al derivado y a su baseline de origen. La inicialización conserva el estado bootstrap y sus gates.
- **REQ-06.** La adopción se limita a nuevas inicializaciones. Se conservan las versiones publicadas, su capacidad de reproducción y la lectura de repositorios legacy en las operaciones soportadas. La transición identifica las combinaciones de versiones compatibles y cómo elegirlas.

## Criterios de aceptación

| ID | Resultado verificable |
| --- | --- |
| AC-01 | `AGENTS.md` lleva al contexto, la norma y los mecanismos disponibles. Se puede añadir una capacidad o agente propio mediante su referencia canónica. |
| AC-02 | Codex carga la entrada común y Claude Code la importa una sola vez. Cada ejecutor realiza una prueba de arranque desde la raíz en cada modo y demuestra que localiza el contexto y reconoce los límites de fase. |
| AC-03 | La salida de derivación y la documentación activa carecen de dependencias específicas de Copilot. La revisión de integridad confirma una sola fuente por responsabilidad. |
| AC-04 | El binario público del Initializer planifica, deriva y valida las salidas en los tres modos. Las condiciones resueltas y no resueltas conservan su semántica. Full mantiene la cobertura del baseline de gobierno. |
| AC-05 | La matriz de compatibilidad registra las parejas de baselines comprobadas y las limitaciones. Los artefactos publicados y los proyectos existentes conservan su identidad y contenido. |
