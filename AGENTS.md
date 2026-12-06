# AGENTS.md

## Inicio de trabajo

Este es el punto de entrada común de JQF SDD Foundation. Para empezar, consulta las [instrucciones SDD](.github/instructions/sdd.instructions.md) y el [índice de capacidades](docs/capabilities/index.md). Carga las referencias de contexto de la capacidad correspondiente antes de actuar. La [guía de arranque](docs/iniciar-proyecto-sdd.md) orienta la primera sesión de un proyecto.

Las [definiciones metodológicas](.github/agents/README.md) y las [skills reutilizables](.github/skills/README.md) se consultan según la tarea. Los [gates](gates/) y el mandato vigente determinan las transiciones aplicables.

Codex carga este archivo como guía de repositorio. Claude Code lo importa desde [CLAUDE.md](CLAUDE.md). Ambos usan las mismas fuentes metodológicas.

## Propósito

Este documento describe los agentes metodológicos que forman parte de JQF SDD Foundation.

Su función es gobernar, documentar, revisar y validar la evolución de proyectos construidos mediante Specification Driven Development (SDD).

Estos agentes forman parte del SDD Harness.

No representan capacidades funcionales de negocio.

No forman un sistema multiagente operativo.

No ejecutan procesos productivos.

---

## Relación con el SDD Harness

Los agentes metodológicos son componentes especializados del SDD Harness.

Su responsabilidad es ayudar a mantener:

* coherencia documental;
* trazabilidad;
* control de alcance;
* readiness;
* validación;
* evolución controlada.

Los agentes metodológicos no sustituyen la validación humana.

Todas las decisiones relevantes permanecen bajo responsabilidad humana.

La norma metodológica canónica es `.github/instructions/sdd.instructions.md`. Los agentes y sus adaptadores la consumen por referencia y no la reproducen.

---

## Adaptadores para Codex

Los adaptadores que permiten seleccionar estos agentes en Codex se encuentran en:

```text
.codex/agents/
```

Las definiciones canónicas permanecen en:

```text
.github/agents/
```

Los archivos TOML de Codex no constituyen una segunda fuente de verdad.

Su función es adaptar cada definición canónica para que Codex pueda seleccionarla y aplicar sus instrucciones dentro del SDD Harness.

Si existe conflicto entre un adaptador TOML y la definición canónica del agente, prevalece la definición ubicada en `.github/agents/`.

---

## Clasificación de agentes

### Agentes de definición

Responsables de transformar contexto y necesidades en artefactos estructurados.

* Specification Agent
* Architect Agent

---

### Agentes de descubrimiento

Responsables de recuperar contexto minimo en proyectos existentes para habilitar evolucion controlada bajo SDD.

* Legacy to SDD Agent

---

### Agentes de planificación

Responsables de transformar definiciones en trabajo estructurado.

* Tasks Planner Agent

---

### Agentes de revisión

Responsables de revisar calidad y coherencia.

* Reviewer Agent
* Documentation Agent

---

### Agentes de consolidacion

Responsables de preparar cierre documental, baseline, deuda residual y puntos de reentrada.

* Consolidation Agent

---

### Agentes de validación

Responsables de verificar readiness y criterios de avance.

* QA Gate Agent

---

### Agentes de transición

Responsables de supervisar el paso desde Structure hacia Development.

* Implementation Agent

---

### Agentes de gobernanza GitHub

Responsables de mantener trazabilidad entre documentación y repositorio.

* GitHub Workflow Agent

---

## Catálogo de agentes

| Agente                | Responsabilidad principal                                        |
| --------------------- | ---------------------------------------------------------------- |
| Legacy to SDD Agent   | Recuperar contexto minimo As-Is para incorporar proyectos existentes al ciclo SDD |
| Specification Agent   | Crear y revisar specifications                                   |
| Architect Agent       | Diseñar estructura documental y arquitectura conceptual          |
| Tasks Planner Agent   | Transformar specifications en tareas trazables                   |
| Reviewer Agent        | Revisar coherencia, alcance y calidad documental                 |
| Documentation Agent   | Mantener documentación consistente y actualizada, distinguiendo entre Foundation y Proyecto Derivado para evitar crear instancias reales dentro de repositorios Foundation. |
| QA Gate Agent         | Validar readiness y cumplimiento de criterios de fase            |
| Consolidation Agent   | Preparar y reportar consolidaciones documentales, baseline, deuda residual y puntos de reentrada sin aprobar gates ni ejecutar cambios fisicos |
| Implementation Agent  | Supervisar la transición controlada hacia Development            |
| GitHub Workflow Agent | Previsto para gestionar trazabilidad entre documentación, issues y repositorio |

---

## Flujo metodológico recomendado

```text
Project Brief
        ↓
Specification Agent
        ↓
Architect Agent
        ↓
Tasks Planner Agent
        ↓
Reviewer Agent
        ↓
Documentation Agent
        ↓
QA Gate Agent
        ↓
Implementation Agent
```

La secuencia puede variar según el proyecto.

El objetivo es garantizar que la implementación nunca preceda a la definición.

### Flujo para proyectos existentes

```text
Proyecto existente
        ↓
Legacy to SDD Agent
        ↓
Reviewer Agent
        ↓
Specification Agent
        ↓
Architect Agent
        ↓
Tasks Planner Agent
```

Este flujo se aplica cuando el proyecto ya existe y requiere reconstruccion minima de contexto antes de continuar bajo SDD.

### Flujo para cierre de capacidades

```text
Capacidad validada
        ↓
Consolidation Agent
        ↓
Reviewer Agent
        ↓
QA Gate Agent
        ↓
Aprobacion humana de cierre
```

Este flujo aplica para preparar Consolidation y Closed. No autoriza Development, no sustituye gates y no ejecuta reorganizacion fisica.
---

## Relación con proyectos derivados

Los proyectos derivados pueden incorporar agentes operativos propios.

Ejemplos:

* agentes de reporting;
* agentes de forecasting;
* agentes analíticos;
* agentes de automatización;
* asistentes especializados.

Los agentes operativos no forman parte de esta Foundation.

Deben documentarse dentro del repositorio correspondiente. Cada proyecto puede enlazar en su `AGENTS.md` el catálogo o las definiciones de sus agentes, las capacidades y sus procedimientos. La [plantilla de AGENTS.md](docs/templates/AGENTS.template.md) muestra los puntos de extensión.

---

## Principios comunes

Todos los agentes metodológicos deben:

* respetar la metodología SDD;
* respetar la precedencia documental;
* evitar implementación prematura;
* mantener trazabilidad;
* priorizar claridad sobre complejidad;
* favorecer la revisión humana;
* evitar duplicación documental.

---

## Fuera de alcance

Los agentes metodológicos no deben:

* implementar runtime;
* seleccionar tecnologías definitivas;
* crear herramientas reales;
* ejecutar integraciones;
* crear automatizaciones productivas;
* sustituir decisiones humanas.

Estas responsabilidades pertenecen a fases posteriores y a repositorios derivados.
