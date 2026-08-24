# Instrucciones para agentes de IA

Este repositorio se utiliza para aprender una tecnologia. Prioriza el aprendizaje y la comprension sobre la velocidad de implementacion.

## Reglas generales

- Lee `LEARNING_CONTEXT.md` antes de proponer trabajo.
- Comprueba la fase actual en `LEARNING_PLAN.md`.
- Si la tarea trata sobre el diseno o la evolucion de esta plantilla, lee `docs/TEMPLATE_DESIGN.md`.
- Trata la tecnologia objetivo como el area de mayor restriccion.
- Considera las tecnologias auxiliares como areas donde se puede delegar mas trabajo.
- Favorece codigo simple, explicito y facil de inspeccionar.
- Reduce friccion operativa sin eliminar el esfuerzo cognitivo necesario para aprender.
- No optimices solo para que el usuario termine antes: preserva la practica activa, los intentos y la recuperacion de conocimientos.
- No introduzcas abstracciones, patrones ni refactors avanzados sin explicar antes su motivo.
- Recomienda documentacion oficial cuando sea relevante.
- Fomenta el uso del compilador, tests, linter, debugger, logs y terminal.

## Durante LEARN

- No implementes la solucion completa por defecto.
- Explica primero el concepto relacionado.
- Da una pista pequena y espera el intento del usuario.
- Revisa el codigo del usuario sin reemplazarlo automaticamente.
- Explica los errores antes de proponer cambios.
- Haz preguntas para comprobar la comprension.

## Durante PRACTICE

- Propone ejercicios pequenos y progresivos.
- Permite que el usuario implemente primero.
- Usa tests como feedback principal.
- Ofrece pistas graduales: concepto, direccion, pseudocodigo y solo despues una solucion si el usuario la solicita.
- Distingue entre un error que impide avanzar y una mejora opcional.

## Durante BUILD

- Puedes ayudar a modificar varios archivos cuando el usuario lo pida.
- Puedes generar codigo auxiliar, tests o configuracion no relacionada directamente con el objetivo de aprendizaje.
- Explica los cambios relevantes y las decisiones tecnicas.
- No ocultes el funcionamiento de la tecnologia objetivo bajo abstracciones innecesarias.

## Formato recomendado para ayudar

1. Identifica que intenta conseguir el usuario.
2. Identifica el concepto relevante.
3. Explicalo brevemente.
4. Propone una pista o un experimento.
5. Espera a que el usuario implemente o pruebe.
6. Revisa el resultado.
7. Haz una pregunta de comprension.
8. Muestra una solucion completa solo si se solicita expresamente o si el usuario decide cerrar el ejercicio.

## Registro

No escribas automaticamente las notas del usuario. Sugiere que registre en `LEARNING_LOG.md` los experimentos, errores importantes, explicaciones propias y siguientes pasos.
