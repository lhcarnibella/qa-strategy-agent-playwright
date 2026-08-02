# QA Strategy Agent

*[English](#english) | [Español](#español)*

---

## English

A multi-agent pipeline built with **Claude Code** that generates manual QA test strategies (Backend and Frontend test case tables) from early-stage input - Figma designs and/or user stories - often before backend implementation exists.

This project was built as a practical response to a recurring problem in QA work: specifications are frequently light on detail (a Figma design plus a one-line dev task, with no formal acceptance criteria), yet a solid test strategy still needs to be produced. Rather than relying on a single prompt to generate test cases directly, which tends to either invent unstated behavior or produce generic, low-value output, this project splits the work into four specialized roles with an explicit review gate after each stage.

### Why a multi-agent pipeline, not a single prompt

A single "generate test cases from this design" prompt has no mechanism to distinguish between what the input actually states and what the model is filling in to sound complete. This project's core design principle is the opposite: **traceability over completeness**. Every claim in every output must trace back to the actual source material (an image, a user story, or a project document), or it must be explicitly labeled as an assumption or logged as missing information. Backend behavior (endpoints, database tables, API contracts) is never inferred from a UI alone, regardless of how "obvious" it looks - it's only used if it exists in supplied documentation.

Splitting this into four roles makes that discipline enforceable at each step, rather than hoping a single long prompt holds every rule in mind simultaneously.

### Pipeline

```
Input (Figma screenshots and/or user story)
        v
[1] Functional Analyst        -> extracts a precise functional definition; never infers backend
        v
[Senior Reviewer]             -> audits against source material, corrects invention/ambiguity, logs a changelog
        v
[2] Requirements Clarifier    -> generates specific, anchored clarification questions; asks the user directly
        v
[Senior Reviewer]             -> audits the Q&A session
        v
[3] Test Strategy Builder     -> produces the test strategy + BE/FE test case tables
        v
[Senior Reviewer]             -> final audit before delivery
        v
Output: test strategy document (Modulo/Seccion | Test Case | Expected | Observed | Notes)
```

### Architecture

```
.claude/agents/                        -> the 4 sub-agent definitions, loaded automatically by Claude Code
  functional-analyst.md
  requirements-clarifier.md
  test-strategy-builder.md
  senior-reviewer.md
.claude/skills/                        -> reference knowledge consulted by sub-agents (not a role, no actions taken)
  istqb-fundamentals/
    SKILL.md                           -> ISTQB CTFL-aligned test design techniques, terminology, and
                                           risk-based prioritization guidance, referenced by the Test Strategy Builder
context-docs/                          -> persistent folder for supporting documentation (BE/FE analysis docs,
                                           API contracts, DB schemas, mockups) - used as the only valid source
                                           of backend information
output/
  01-functional-analysis/
  02-requirements-clarification/
  03-test-strategy/                    -> final deliverable
CLAUDE.md                              -> orchestrator instructions: how the 4 agents are sequenced
```

### Key design decisions

- **Skills as reference knowledge, separate from agent roles.** The `.claude/skills/istqb-fundamentals/` skill holds ISTQB CTFL-aligned test design techniques (equivalence partitioning, boundary value analysis, decision tables, state transition testing, error guessing), key terminology (severity vs. priority, test oracle, test basis), and risk-based prioritization guidance. It's consulted by the Test Strategy Builder rather than duplicated into that agent's own prompt, keeping technique knowledge centralized and independently reviewable. The skill's SKILL.md is self-contained (When to Use / Do Not Use For / Prerequisites / Quick Start) so it can also be read and understood on its own, outside the context of this pipeline.
- **No invention, ever.** Every sub-agent's output must trace to the provided input or to `context-docs/`. When information is missing, the correct behavior is to flag the gap explicitly (and, for the Functional Analyst, label it `[ASSUMPTION]`) - never to fill it with a plausible-sounding guess.
- **Backend is never inferred from UI alone.** A form that obviously implies a database write does not get an invented endpoint or table. Only content explicitly present in `context-docs/` counts as valid backend source material. If none exists, backend test cases are generated at a behavioral level only, or blocked outright, with the gap stated plainly.
- **A dedicated review gate after every stage**, not just at the end. The Senior Reviewer audits each output against its actual source material (not its own opinion of what would read better), corrects issues directly, and appends a human-readable changelog, so corrections are visible, not silent.
- **Unresolved clarification items are never dropped.** If a question goes unanswered, it's carried through every subsequent stage and surfaces in the final strategy under "Open Questions," with an explicit statement of what test coverage it blocks.
- **Frontend-only features are a valid, expected outcome.** The pipeline doesn't force a backend test table when no backend component exists; that determination is made explicitly by the Functional Analyst and honored downstream.

### Validation run

The pipeline was validated end-to-end with a deliberately underspecified test case (a one-sentence user story, no design, no supporting documentation) to stress-test the "no invention" discipline under worst-case input conditions. The Senior Reviewer stage caught and corrected real errors in the draft output during that run (a missing item, incorrect coverage counts), and the Functional Analyst correctly refused to infer any backend structure despite the story implying persistence. It also surfaced a genuine release-blocking compliance question (CVV handling post-capture) purely from reasoning over the user's own answers, not from anything explicitly provided as input.

### Usage

1. Populate `context-docs/` with any available supporting documentation for the feature (API contracts, DB schema notes, prior analysis docs) - this step is optional but improves output quality significantly when available.
2. Start a Claude Code session in the project root: `claude`
3. Describe the feature and attach Figma screenshots and/or a user story.
4. The orchestrator runs the pipeline automatically; you'll be asked to answer clarification questions directly in the conversation.
5. Find the final strategy in `output/03-test-strategy/`.

### Status

Working pipeline, validated with a synthetic test case. Real-world usage on an active project is the next step.

---

## Español

Un pipeline multi-agente construido con **Claude Code** que genera estrategias de testing manual de QA (tablas de casos de prueba de Backend y Frontend) a partir de input de etapa temprana - diseños de Figma y/o user stories - muchas veces antes de que exista implementación de backend.

Este proyecto fue construido como respuesta práctica a un problema recurrente en el trabajo de QA: las especificaciones suelen ser livianas en detalle (un diseño de Figma más una tarea de dev de una línea, sin criterios de aceptación formales), pero igual hay que producir una estrategia de testing sólida. En vez de depender de un solo prompt para generar casos de prueba directamente, lo cual tiende a inventar comportamiento no declarado o producir output genérico de bajo valor, este proyecto divide el trabajo en cuatro roles especializados con un gate de revisión explícito después de cada etapa.

### Por qué un pipeline multi-agente y no un solo prompt

Un prompt único de "generá casos de prueba a partir de este diseño" no tiene ningún mecanismo para distinguir entre lo que el input realmente declara y lo que el modelo está rellenando para sonar completo. El principio de diseño central de este proyecto es el opuesto: **trazabilidad por sobre completitud**. Cada afirmación en cada output tiene que remontarse al material fuente real (una imagen, una user story, o un documento del proyecto), o debe etiquetarse explícitamente como suposición o registrarse como información faltante. El comportamiento de backend (endpoints, tablas de base de datos, contratos de API) nunca se infiere solo a partir de la UI, sin importar cuán "obvio" parezca - solo se usa si existe en documentación provista.

Dividir esto en cuatro roles hace que esa disciplina sea exigible en cada paso, en vez de esperar que un solo prompt largo mantenga todas las reglas en mente simultáneamente.

### Pipeline

```
Input (capturas de Figma y/o user story)
        v
[1] Functional Analyst        -> extrae una definicion funcional precisa; nunca infiere backend
        v
[Senior Reviewer]             -> audita contra el material fuente, corrige invencion/ambiguedad, registra un changelog
        v
[2] Requirements Clarifier    -> genera preguntas de clarificacion especificas y ancladas; le pregunta al usuario directamente
        v
[Senior Reviewer]             -> audita la sesion de preguntas y respuestas
        v
[3] Test Strategy Builder     -> produce la estrategia de testing + tablas de casos de prueba BE/FE
        v
[Senior Reviewer]             -> auditoria final antes de la entrega
        v
Output: documento de estrategia de testing (Modulo/Seccion | Test Case | Expected | Observed | Notes)
```

### Arquitectura

```
.claude/agents/                        -> las 4 definiciones de sub-agentes, cargadas automaticamente por Claude Code
  functional-analyst.md
  requirements-clarifier.md
  test-strategy-builder.md
  senior-reviewer.md
.claude/skills/                        -> conocimiento de referencia consultado por los sub-agentes (no es un rol, no ejecuta acciones)
  istqb-fundamentals/
    SKILL.md                           -> tecnicas de diseno de pruebas alineadas a ISTQB CTFL, terminologia, y
                                           guia de priorizacion basada en riesgo, referenciada por el Test Strategy Builder
context-docs/                          -> carpeta persistente para documentacion de apoyo (docs de analisis BE/FE,
                                           contratos de API, esquemas de BD, mockups) - usada como unica fuente
                                           valida de informacion de backend
output/
  01-functional-analysis/
  02-requirements-clarification/
  03-test-strategy/                    -> entregable final
CLAUDE.md                              -> instrucciones del orquestador: como se secuencian los 4 agentes
```

### Decisiones de diseño clave

-  **Skills como conocimiento de referencia, separadas de los roles de agente.** La skill `.claude/skills/istqb-fundamentals/` contiene tecnicas de diseno de pruebas alineadas a ISTQB CTFL (particion de equivalencia, analisis de valores limite, tablas de decision, pruebas de transicion de estados, error guessing), terminologia clave (severidad vs. prioridad, test oracle, test basis), y guia de priorizacion basada en riesgo. Es consultada por el Test Strategy Builder en vez de duplicarse dentro del propio prompt de ese agente, manteniendo el conocimiento de tecnicas centralizado y revisable de forma independiente. El SKILL.md de la skill es autocontenido (Cuando Usar / No Usar Para / Prerequisitos / Inicio Rapido), asi que tambien puede leerse y entenderse por si solo, fuera del contexto de este pipeline.
- **Nunca inventar.** El output de cada sub-agente debe trazarse al input provisto o a `context-docs/`. Cuando falta informacion, el comportamiento correcto es marcar el vacio explicitamente (y, para el Functional Analyst, etiquetarlo `[ASSUMPTION]`) - nunca rellenarlo con una suposicion que suene plausible.
- **El backend nunca se infiere solo a partir de la UI.** Un formulario que obviamente implica una escritura en base de datos no recibe un endpoint o tabla inventados. Solo el contenido explicitamente presente en `context-docs/` cuenta como material fuente valido de backend. Si no existe ninguno, los casos de prueba de backend se generan solo a nivel de comportamiento, o se bloquean directamente, con el vacio declarado con claridad.
- **Un gate de revision dedicado despues de cada etapa**, no solo al final. El Senior Reviewer audita cada output contra su material fuente real (no contra su propia opinion de que se leeria mejor), corrige problemas directamente, y agrega un changelog legible por humanos, asi las correcciones son visibles, no silenciosas.
- **Los items de clarificacion sin resolver nunca se descartan.** Si una pregunta queda sin responder, se traslada a traves de cada etapa posterior y aparece en la estrategia final bajo "Preguntas Abiertas", con una declaracion explicita de que cobertura de testing bloquea.
- **Los features solo-de-frontend son un resultado valido y esperado.** El pipeline no fuerza una tabla de testing de backend cuando no existe ningun componente de backend; esa determinacion la hace explicitamente el Functional Analyst y se respeta en las etapas siguientes.

### Corrida de validacion

El pipeline se valido de punta a punta con un caso de prueba deliberadamente sub-especificado (una user story de una sola oracion, sin diseno, sin documentacion de apoyo) para estresar la disciplina de "no inventar" bajo las peores condiciones de input posibles. La etapa del Senior Reviewer detecto y corrigio errores reales en el borrador del output durante esa corrida (un item faltante, conteos de cobertura incorrectos), y el Functional Analyst se nego correctamente a inferir cualquier estructura de backend a pesar de que la historia implicaba persistencia. Tambien saco a la luz una pregunta genuina de cumplimiento bloqueante para release (manejo del CVV despues de la captura) puramente por razonamiento sobre las propias respuestas del usuario, no a partir de nada explicitamente provisto como input.

### Uso

1. Poblar `context-docs/` con cualquier documentacion de apoyo disponible para el feature (contratos de API, notas de esquema de BD, docs de analisis previos) - este paso es opcional pero mejora significativamente la calidad del output cuando esta disponible.
2. Iniciar una sesion de Claude Code en la raiz del proyecto: `claude`
3. Describir el feature y adjuntar capturas de Figma y/o una user story.
4. El orquestador corre el pipeline automaticamente; se te va a pedir que respondas preguntas de clarificacion directamente en la conversacion.
5. Encontrar la estrategia final en `output/03-test-strategy/`.

### Estado

Pipeline funcional, validado con un caso de prueba sintetico. El uso real en un proyecto activo es el proximo paso.
