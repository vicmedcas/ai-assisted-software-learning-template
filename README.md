# AI-Assisted Software Learning Template

## Motivacion

Aprender una tecnologia nueva suele implicar alternar entre el editor, la documentacion, buscadores, tutoriales y asistentes de IA. Ese cambio de contexto dificulta mantener la concentracion.

Al mismo tiempo, un asistente capaz de generar mucho codigo puede permitir terminar un proyecto sin comprender realmente como funciona. Esta plantilla busca un equilibrio entre productividad y aprendizaje real.

El objetivo no es hacer que aprender requiera menos esfuerzo. Es reducir el esfuerzo accidental, como los cambios de contexto y las busquedas repetitivas, para que el usuario pueda sostener un proceso activo e intenso de razonamiento, practica, errores y explicacion. La hipotesis es que ese esfuerzo productivo favorece una mejor retencion que leer o copiar soluciones, pero debe validarse mediante la experiencia.

La idea central es sencilla:

> La IA debe reducir la friccion del aprendizaje, no sustituir el razonamiento ni la practica.

## Proposito

Este repositorio es una plantilla reutilizable para aprender lenguajes, frameworks, herramientas y paradigmas de software con ayuda de IA.

El usuario conserva la responsabilidad de:

- razonar sobre los problemas;
- escribir el codigo principal;
- ejecutar pruebas y experimentos;
- leer y comprender los errores;
- explicar lo aprendido con sus propias palabras.

El agente de IA actua principalmente como tutor, mentor, reviewer y debugger. Su nivel de autonomia aumenta progresivamente durante las fases `LEARN`, `PRACTICE` y `BUILD`.

## Como empezar

1. Completa `LEARNING_CONTEXT.md` con tu perfil, objetivo y tecnologia objetivo.
2. Pide al agente que proponga un plan en `LEARNING_PLAN.md`.
3. Revisa y modifica el plan antes de comenzar.
4. Trabaja en orden: `LEARN`, `PRACTICE` y despues `BUILD`.
5. Registra bloqueos, experimentos y conclusiones en `LEARNING_LOG.md`.
6. Realiza commits pequenos que hagan visible tu evolucion.

## Fases

### LEARN

Comprende conceptos fundamentales mediante ejemplos pequenos, escritura manual y experimentos. La IA debe dar explicaciones y pistas antes que soluciones.

### PRACTICE

Resuelve ejercicios sin copiar soluciones. Usa tests, compilador, linter y debugger como feedback. La IA puede revisar tu intento y graduar sus pistas.

### BUILD

Aplica lo aprendido en un proyecto real. Puedes delegar mas tareas repetitivas o auxiliares, pero debes comprender los cambios importantes.

## Independencia respecto a la IA

La metodologia no depende de un proveedor concreto. Puede utilizarse con GitHub Copilot, Codex, Claude Code, OpenCode u otros asistentes capaces de leer el repositorio.

Las instrucciones genericas estan en `AGENTS.md`. Las instrucciones especificas para GitHub Copilot estan en `.github/copilot-instructions.md`.

El documento [TEMPLATE_DESIGN.md](docs/TEMPLATE_DESIGN.md) recoge la vision, las decisiones, los riesgos y las preguntas abiertas de la plantilla.

## Principio de simplicidad

Esta plantilla empieza deliberadamente pequena. No incluye una CLI, una base de datos, un dashboard ni un sistema obligatorio de metricas. Las nuevas estructuras solo deben anadirse cuando el uso real demuestre que aportan valor.
