# Incorporar un proyecto existente a JQF SDD Foundation

## Preparar el contexto

Identifica el estado del repositorio y la baseline de Foundation que se usará. Registra en el índice de contexto las instrucciones SDD vigentes y la fuente de las definiciones reutilizables. La Foundation puede consultarse desde una referencia versionada o desde un checkout local de esa misma versión.

Revisa el `AGENTS.md` existente antes de añadir o ajustar las rutas del proyecto. Usa la [plantilla de entrada común](AGENTS.template.md) para localizar el Project Brief, el contexto y los recursos metodológicos disponibles. Si el proyecto admite Claude Code, añade o actualiza su `CLAUDE.md` con `@AGENTS.md` y conserva los ajustes propios de Claude Code que sigan vigentes.

## Reconstruir el estado As-Is

Abre una sesión desde la raíz con Codex o Claude Code. Enlaza en `AGENTS.md` la definición de **Legacy to SDD Agent** de la baseline seleccionada y localiza su skill **Legacy to SDD**. Consulta los complementos de discovery que apliquen según la evidencia.

Solicitud de arranque:

> Evalúa el estado As-Is con Legacy to SDD. Identifica el tipo de repositorio y proyecto, sus componentes principales, la documentación disponible y los riesgos relevantes. Cita la evidencia y marca como UNKNOWN los hechos que no puedas verificar. Prepara el assessment inicial de readiness SDD.

Usa el assessment para decidir los siguientes pasos. La evolución posterior se rige por el modo, la fase y los gates del proyecto.
