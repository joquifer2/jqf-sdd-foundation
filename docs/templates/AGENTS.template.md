# AGENTS.md

Este es el punto de entrada operativo de **{{PROJECT_NAME}}**.

## Antes de actuar

1. Consulta el [Project Brief](docs/project_brief.md) para identificar alcance, modo SDD y riesgos.
2. Lee el [índice de contexto](docs/context_refs.md) y las fuentes obligatorias aplicables.
3. Localiza las instrucciones SDD que el índice vincula a la baseline del proyecto. Consulta los artefactos de fase y el mandato vigente antes de realizar cambios.

Ajusta los enlaces si el proyecto utiliza rutas diferentes.

## Recursos de trabajo

Registra solo las rutas y fuentes disponibles. Indica en el índice de contexto el origen de los recursos consultados desde la Foundation.

| Recurso | Ruta o referencia canónica |
| --- | --- |
| Definiciones de agentes metodológicos disponibles | {{METHODOLOGICAL_AGENTS}} |
| Skills disponibles | {{SKILLS}} |
| Gates y evidencias aplicables | {{GATES_AND_EVIDENCE}} |
| Especificaciones y procedimientos del proyecto | {{PROJECT_DOCUMENTATION}} |
| Planificación y seguimiento | {{TASKS_REFERENCE}} |
| Fuentes funcionales responsables | {{SOURCE_OF_TRUTH}} |

## Agentes y capacidades del proyecto

Enlaza cada agente o capacidad aplicable con su especificación o definición y su ámbito de uso. Si el proyecto ya dispone de un catálogo, enlázalo aquí. Las instrucciones de trabajo y las evaluaciones de cada agente pueden localizarse desde el catálogo o los documentos que las mantienen.

| Agente o capacidad | Ámbito de uso | Fuente responsable |
| --- | --- | --- |
| {{NAME}} | {{SCOPE}} | {{CANONICAL_REFERENCE}} |

Los adaptadores opcionales de cada ejecutor remiten a estas fuentes. Para Claude Code, añade junto a este archivo un `CLAUDE.md` con `@AGENTS.md` y los ajustes propios que necesite el proyecto.
