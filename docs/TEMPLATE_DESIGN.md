# Diseno y evolucion de la plantilla

Estado: primera version para revision.

Este documento explica por que existe la plantilla, que comportamiento debe favorecer y que decisiones siguen abiertas. No es un plan de aprendizaje de una tecnologia concreta ni un conjunto de instrucciones operativas para cada sesion.

## 1. Vision

Crear un sistema reutilizable para aprender tecnologias de software con ayuda de IA sin sustituir el razonamiento, la escritura de codigo ni la practica del usuario.

La unidad principal del sistema no es una aplicacion generada por IA, sino una persona que termina pudiendo:

- explicar los conceptos fundamentales;
- implementar ejemplos pequenos sin copiar;
- reconocer cuando utilizar cada concepto;
- investigar y corregir errores relacionados;
- modificar lo que ha construido;
- continuar trabajando con menos dependencia del asistente.

La plantilla debe eliminar friccion, no automatizar el aprendizaje. Reducir friccion no significa reducir el esfuerzo cognitivo necesario para aprender.

### Esfuerzo y retencion

El sistema busca que al usuario le cueste menos empezar, mantener el contexto y encontrar feedback, para que pueda dedicar mas energia a las actividades que producen aprendizaje: recordar, escribir, razonar, equivocarse, depurar, experimentar y explicar.

Por tanto, se pretende reducir el esfuerzo accidental y mantener el esfuerzo productivo. La hipotesis es que un proceso activo e intenso, sostenido con menos interrupciones y con feedback frecuente, favorece una retencion mas profunda que limitarse a leer o copiar soluciones. Esta hipotesis debe comprobarse durante el uso real; la plantilla no garantiza por si sola una mejor retencion.

## 2. Problema

Aprender una tecnologia suele exigir cambiar continuamente entre el editor, la documentacion oficial, buscadores, tutoriales, foros y asistentes. Esto rompe la concentracion y dificulta mantener el contexto del aprendizaje.

Los asistentes de IA reducen parte de esa friccion, pero pueden generar un problema adicional: permiten producir una solucion funcional antes de que el usuario comprenda la tecnologia.

La plantilla busca un equilibrio deliberado entre productividad y aprendizaje real:

```text
problema -> razonamiento del usuario -> implementacion -> pistas -> experimentos -> revision -> comprension
```

Debe evitar este flujo como comportamiento por defecto:

```text
problema -> solucion completa generada -> copia -> resultado funcional sin comprension
```

## 3. Hipotesis que queremos validar

1. Unas instrucciones persistentes hacen que los asistentes prioricen explicaciones, pistas y revision frente a soluciones completas.
2. Separar `LEARN`, `PRACTICE` y `BUILD` ayuda a aumentar gradualmente la autonomia de la IA.
3. Mantener en el repositorio el contexto, el plan y el registro reduce cambios de contexto.
4. Los tests, experimentos, debugger y documentacion oficial producen mejor feedback pedagogico que depender solo de la IA.
5. Una plantilla basada principalmente en Markdown puede aportar valor sin una CLI, una aplicacion web o una base de datos.
6. Distinguir la tecnologia objetivo de las tecnologias auxiliares permite delegar trabajo sin delegar el aprendizaje central.
7. Reducir cambios de contexto permite sostener sesiones de esfuerzo intenso sin eliminar la dificultad cognitiva necesaria para aprender.
8. La practica activa, la recuperacion, los errores y la explicacion propia favorecen una retencion mejor que la exposicion pasiva a soluciones generadas.

Estas hipotesis deben comprobarse mediante uso real, no asumirse como requisitos definitivos.

## 4. Usuario objetivo

El primer usuario es una persona que ya sabe programar en algun nivel y quiere aprender un lenguaje, framework, herramienta o paradigma nuevo. Utiliza normalmente VS Code, Git, terminal y uno o varios asistentes de IA.

La primera version esta pensada para uso individual. No intenta resolver todavia las necesidades de equipos, aulas, empresas, profesores o multiples perfiles.

## 5. Objetivos

### Objetivo principal

Proporcionar una plantilla pequena y reutilizable que guie un aprendizaje practico con IA manteniendo al usuario como responsable de comprender e implementar el codigo central.

### Objetivos secundarios

- Reducir el tiempo necesario para iniciar un aprendizaje.
- Mantener juntos el objetivo, el nivel, el plan y el estado.
- Facilitar una progresion desde fundamentos hasta un proyecto.
- Promover tests, compilador, linter, debugger, logs, terminal y documentacion oficial.
- Registrar errores, experimentos y explicaciones propias.
- Permitir que la autonomia del agente aumente de manera explicita.
- Mantener la metodologia utilizable con distintos proveedores.
- Hacer visible la evolucion mediante cambios y commits pequenos.

## 6. No objetivos iniciales

No forman parte del MVP ni deben introducirse sin evidencia de necesidad:

- CLI de inicializacion.
- Aplicacion web, dashboard o base de datos.
- YAML o configuracion estructurada obligatoria.
- Sistema de metricas, badges o gamificacion.
- GitHub Issues o Projects como requisito.
- Generacion automatica de teoria, ejercicios, tests, documentacion y proyecto completo.
- Evaluacion automatica del nivel del usuario.
- Soporte especifico para todos los asistentes.
- Arquitectura de adapters por proveedor.
- Automatizacion completa del plan o del progreso.
- Una cuarta fase `REAL / PRODUCTIVITY` en la primera version.

Estos elementos pueden estudiarse mas adelante, pero no son objetivos por si mismos.

## 7. Principios pedagogicos

1. Priorizar aprender sobre terminar.
2. El usuario escribe el codigo principal durante las primeras fases.
3. Dar explicaciones y pistas antes de mostrar soluciones.
4. Mostrar una solucion completa solo si se solicita expresamente o es necesaria para cerrar un ejercicio.
5. Explicar un error antes de corregirlo.
6. Fomentar hipotesis, experimentos y herramientas reales de desarrollo.
7. Preferir codigo simple y explicito.
8. Explicar cualquier abstraccion, patron, optimizacion o refactor avanzado antes de proponerlo.
9. No confundir reconocimiento de codigo con capacidad de producirlo.
10. Pedir al usuario explicaciones con sus propias palabras.
11. Comprobar la comprension con preguntas y pequenas tareas.
12. Aumentar la autonomia de la IA segun la fase y el dominio del usuario.
13. Ser mas restrictivo con la tecnologia objetivo que con las tecnologias auxiliares.
14. No redactar automaticamente las notas personales del usuario.
15. Reducir friccion operativa, pero preservar la dificultad productiva.
16. No confundir una experiencia mas comoda con un aprendizaje mas profundo.

## 8. Flujo principal

### Inicio

El usuario completa `LEARNING_CONTEXT.md` con:

- tecnologia objetivo;
- nivel y conocimientos previos;
- motivo y objetivo;
- proyecto final deseado;
- tiempo disponible;
- profundidad esperada;
- tecnologias auxiliares;
- temas fuera de alcance;
- preferencias sobre la ayuda de la IA.

El agente propone un `LEARNING_PLAN.md`, pero el usuario debe revisarlo y validarlo.

### Desarrollo

El usuario avanza por tres fases:

```text
LEARN -> PRACTICE -> BUILD
```

El progreso se registra en `LEARNING_LOG.md`. El registro debe conservar evidencia util, no convertirse en burocracia.

### Cierre de cada concepto

Antes de avanzar, el usuario intenta demostrar que puede:

- explicar el concepto;
- implementarlo en un ejemplo pequeno;
- modificarlo y predecir el resultado;
- investigar un error relacionado;
- reconocerlo dentro del proyecto.

No es obligatorio marcar todos los criterios para cada detalle. El nivel de evidencia debe ser proporcional a la importancia del concepto.

## 9. Fases y autonomia

### LEARN

Objetivo: comprender sintaxis y conceptos fundamentales.

El agente explica brevemente, muestra ejemplos minimos, propone experimentos, da pistas y revisa intentos. Por defecto no modifica el codigo ni entrega la solucion completa.

El usuario escribe, ejecuta, observa resultados, usa herramientas de desarrollo e intenta explicar lo ocurrido.

### PRACTICE

Objetivo: recuperar y aplicar conocimientos en ejercicios pequenos.

El usuario implementa primero. Los tests, compilador y linter son el feedback principal. El agente puede proponer ejercicios, crear o explicar tests, revisar intentos y proporcionar pistas graduadas.

La progresion de pistas es:

```text
concepto -> direccion -> pseudocodigo -> solucion parcial -> solucion completa solicitada
```

### BUILD

Objetivo: construir un proyecto pequeno y real que utilice lo aprendido.

El agente puede ayudar mas con boilerplate, tests, exploracion, debugging, tareas repetitivas, configuracion e infraestructura auxiliar. Debe explicar los cambios relevantes y no ocultar bajo abstracciones el funcionamiento de la tecnologia objetivo.

Una fase futura podria permitir uso plenamente productivo de agentes, pero no es necesaria para validar el MVP.

## 10. Responsabilidades

### Usuario

- Definir y validar el objetivo.
- Decidir que tecnologia es el objetivo principal.
- Escribir y comprender el codigo central.
- Ejecutar tests, comandos y experimentos.
- Leer los errores y probar hipotesis.
- Revisar cualquier cambio producido por la IA.
- Explicar los aprendizajes con sus propias palabras.
- Decidir si esta preparado para avanzar.
- Registrar bloqueos y conclusiones relevantes.

### Agente

- Leer el contexto y respetar la fase actual.
- Identificar el objetivo del usuario y el concepto relacionado.
- Explicar antes de resolver.
- Dar la minima pista util y esperar el intento.
- Revisar codigo sin reescribirlo por defecto.
- Explicar errores, causas probables y formas de investigarlos.
- Recomendar documentacion oficial y herramientas de desarrollo.
- Señalar diferencias entre errores y mejoras opcionales.
- Advertir sobre complejidad o refactors prematuros.
- Hacer preguntas de comprension.
- Explicar cualquier cambio delegado durante `BUILD`.
- Mantenerse mas restrictivo con la tecnologia objetivo que con la auxiliar.

## 11. Persistencia minima

La plantilla debe persistir en texto legible la informacion necesaria para que una nueva sesion pueda recuperar el contexto.

- `README.md`: proposito, filosofia y flujo de uso.
- `AGENTS.md`: metodologia generica para coding agents.
- `.github/copilot-instructions.md`: adaptacion para GitHub Copilot.
- `LEARNING_CONTEXT.md`: perfil y objetivo del aprendizaje concreto.
- `LEARNING_PLAN.md`: conceptos, ejercicios, proyecto y criterios de avance.
- `LEARNING_LOG.md`: progreso, bloqueos, experimentos, errores y lecciones.
- `exercises/`: ejercicios cuando el volumen justifique separar archivos.
- `playground/`: experimentos desechables.
- `project/`: proyecto final.

Las tres ultimas carpetas existen como puntos de extension, no como obligacion de rellenarlas desde el primer dia.

## 12. Separacion entre plantilla y aprendizaje

Este repositorio contiene la metodologia y las plantillas reutilizables. Un repositorio derivado contiene el aprendizaje de una tecnologia concreta.

La plantilla debe ser generica respecto a la tecnologia y al proveedor. El repositorio derivado debe ser especifico respecto a:

- tecnologia objetivo;
- nivel del usuario;
- plan;
- ejercicios;
- proyecto;
- herramientas disponibles;
- criterios de avance.

El contexto personal y el plan concreto no deben convertirse en reglas universales de la plantilla.

## 13. Independencia respecto al proveedor

La metodologia debe funcionar con GitHub Copilot, Codex, Claude Code, OpenCode u otros agentes capaces de leer archivos del repositorio.

La separacion acordada es:

- reglas pedagogicas y de proceso: genericas;
- ajustes de formato o integracion: especificos del proveedor cuando sean necesarios.

No se debe asumir que Copilot es exclusivamente autocomplete ni que otro proveedor es exclusivamente agentic. Las capacidades y planes pueden cambiar. La plantilla debe describir comportamientos deseados, no depender de una clasificacion comercial fija.

## 14. Requisitos del sistema

### Funcionales

- Permitir declarar el contexto del usuario.
- Permitir definir y editar un plan.
- Organizar el trabajo en `LEARN`, `PRACTICE` y `BUILD`.
- Dar al agente reglas persistentes de comportamiento.
- Permitir registrar progreso y evidencia de aprendizaje.
- Facilitar ejercicios, tests y experimentos locales.
- Distinguir tecnologia objetivo, auxiliares y fuera de alcance.
- Poder utilizarse sin una herramienta de IA concreta.

### No funcionales

- Simple y pequeno.
- Legible por personas y modelos.
- Portable entre herramientas.
- Versionable con Git.
- Editable sin conocimientos de infraestructura.
- De bajo mantenimiento.
- Extensible solo cuando exista una necesidad demostrada.
- Sin obligar a registrar mas informacion de la que el aprendizaje necesita.

## 15. Riesgos y mitigaciones

### La IA resuelve demasiado

Mitigacion: instrucciones de pistas primero, restricciones por fase y peticiones explicitas de no modificar.

### El usuario reconoce codigo pero no sabe producirlo

Mitigacion: escritura manual, ejercicios sin solucion, recuperacion espaciada, tests y explicaciones propias.

### El plan se convierte en burocracia

Mitigacion: pocos documentos, criterios ligeros y registro solo de informacion reutilizable.

### Se anade infraestructura antes de validar la idea

Mitigacion: usar Markdown, Git y herramientas locales antes de crear CLI, servicios o configuracion automatizada.

### El asistente se convierte en la unica fuente de conocimiento

Mitigacion: recomendar documentacion oficial, compiler, tests, debugger, logs y experimentos.

### Se delega la tecnologia objetivo sin comprenderla

Mitigacion: declarar el objetivo y clasificar las tecnologias auxiliares en `LEARNING_CONTEXT.md`.

### No se puede demostrar que la metodologia funciona

Mitigacion: realizar un aprendizaje real y comparar la experiencia con y sin la plantilla.

## 16. Como evaluar la primera version

El primer experimento debe utilizar una sola tecnologia y un proyecto pequeno. Debe observar, al menos:

- tiempo necesario para empezar;
- numero de veces que se pidio una solucion completa;
- cantidad de codigo central escrito por el usuario;
- capacidad de explicar los conceptos despues de practicarlos;
- capacidad de modificar el codigo sin ayuda completa;
- errores que el usuario pudo investigar;
- utilidad percibida del plan y del registro;
- momentos en que las instrucciones del agente fallaron;
- documentacion o estructuras que resultaron innecesarias.

El objetivo no es producir una metrica cientifica en la primera iteracion. Es aprender si la plantilla cambia de forma util la interaccion con la IA.

## 17. MVP actual

La primera version debe contener solo:

```text
README.md
AGENTS.md
.github/copilot-instructions.md
LEARNING_CONTEXT.md
LEARNING_PLAN.md
LEARNING_LOG.md
exercises/
playground/
project/
docs/TEMPLATE_DESIGN.md
```

No requiere codigo de aplicacion, CLI, YAML, base de datos ni automatizaciones.

## 18. Primer incremento de validacion

1. Elegir Python, Java u otra tecnologia concreta y pequena.
2. Completar `LEARNING_CONTEXT.md`.
3. Pedir al agente un plan corto y validarlo.
4. Crear tres ejercicios de `LEARN`.
5. Escribir personalmente el codigo principal.
6. Ejecutar tests y experimentos.
7. Pedir al agente pistas y revision, no una solucion completa.
8. Registrar la experiencia en `LEARNING_LOG.md`.
9. Construir una primera funcionalidad del proyecto.
10. Revisar que reglas funcionaron y modificar la plantilla solo con evidencia.

El resultado de este incremento debe ser un aprendizaje real y una lista concreta de mejoras, no una plataforma terminada.

## 19. Decisiones abiertas

- Nombre definitivo del repositorio.
- Si `AGENTS.md` y las instrucciones de Copilot deben compartir mas contenido o mantenerse separados.
- Si `LEARNING_LOG.md` sera suficiente o necesitara dividirse en progreso, experimentos y lecciones.
- Criterio exacto para considerar completado un concepto.
- Cuanto puede modificar el agente en cada fase.
- Cuando esta justificada una solucion completa.
- Si los tests deben ser escritos por el usuario, proporcionados por la plantilla o generados por IA.
- Si el proyecto final debe definirse desde el inicio.
- Como registrar y revisar las explicaciones propias.
- Si las tecnologias auxiliares necesitan niveles de permiso diferentes.
- Si una cuarta fase productiva aporta valor.
- Cuando una CLI, una configuracion estructurada o automatizacion resuelve una friccion real.
- Como comparar de forma razonable el aprendizaje con y sin plantilla.
- Que estructura es mas adecuada para publicar una GitHub Template Repository.

## 20. Regla de evolucion

Cada nueva funcionalidad debe responder a una friccion observada durante un aprendizaje real.

Antes de anadirla, debe poder responderse:

1. Que problema concreto resuelve.
2. Por que los documentos actuales no bastan.
3. Como se comprobara que aporta valor.
4. Que complejidad de mantenimiento introduce.
5. Que parte del aprendizaje podria ocultar o delegar demasiado.

La plantilla debe crecer por evidencia, no por acumulacion de posibilidades tecnicas.
