---
title: "Lección 3 - Modos de agente: Plan y Autopilot"
description: "Acuerda un enfoque con Plan, crea el filtrado desde una incidencia con Autopilot y revisa el resultado en Interactive."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Ya has añadido una pequeña funcionalidad al proyecto. Los cambios mayores necesitan un proceso más completo. GitHub Copilot CLI puede adaptarse al flujo de trabajo de una organización para que creemos lo que necesitamos de la forma adecuada. En esta lección iniciarás un flujo de desarrollo con agentes a partir de una incidencia: definirás una funcionalidad, comprobarás el código, validarás su comportamiento y, finalmente, la combinarás en el proyecto.

> [!NOTE]
> Utilizarás la misma conversación y rama durante el flujo de la funcionalidad. En un proyecto habitual podrías separar las ramas o las PR, pero este taller agrupa el trabajo para centrarse en los conceptos principales.

En esta lección vas a iniciar una conversación desde una incidencia de GitHub, definir los requisitos en modo Plan, implementar la funcionalidad con Autopilot, revisar el código y probarla manualmente en un navegador reenviado. En las siguientes lecciones actualizarás las instrucciones, personalizarás la habilidad `quality-checks`, añadirás validación MCP, crearás un agente QA y abrirás la PR de la funcionalidad.

## Escenario

El catálogo de Tailspin Toys está creciendo y los visitantes necesitan filtrar los juegos por categoría y editorial. La incidencia del backlog describe la funcionalidad, pero hay detalles —como la combinación de categorías— que deben acordarse antes de programar. Utilizarás Plan para tomar esas decisiones y, después, autorizarás una implementación acotada con Autopilot.

## Antecedentes

La IA no cambia los fundamentos del desarrollo. Un flujo de trabajo habitual incluye:

1. Partir de una incidencia que describa el trabajo.
2. Planificar qué se debe crear.
3. Implementar y revisar el código.
4. Ejecutar pruebas para validar el código.
5. Validar manualmente la funcionalidad.
6. Crear una solicitud de incorporación de cambios (PR).
7. Combinar el código después de que se revise y se superen las comprobaciones de integración continua.

> [!NOTE]
> Los detalles varían entre equipos y organizaciones, pero muchos procesos siguen un enfoque parecido.

## Modos de conversación

El **modo de conversación** controla la autonomía del agente. Pulsa <kbd>Shift</kbd>+<kbd>Tab</kbd> para cambiar de modo:

- **Interactive**: trabajas con el agente; este propone cambios y espera tus indicaciones.
- **Plan**: el agente prepara un plan y no puede editar los archivos del proyecto.
- **Autopilot**: el agente trabaja de forma autónoma, escribe código, ejecuta pruebas e itera hasta completar la tarea.

Empieza en Plan, revisa el plan y, después, utiliza Autopilot para implementarlo.

## Parte de la incidencia

1. Vuelve a tu Codespace y comprueba que la PR de valoraciones por estrellas se ha combinado.
2. Abre un terminal si todavía no lo tienes abierto y actualiza `main`. Crea una rama para el filtrado:

   ```bash
   git checkout main
   git pull --ff-only
   git checkout -b game-filters-cli
   ```

3. Inicia Copilot CLI:

   ```bash
   copilot --yolo
   ```

4. Pulsa <kbd>Tab</kbd> dos veces para abrir la pestaña **Issues**.
5. Pulsa <kbd>A</kbd> para mostrar todas las incidencias.
6. Con las flechas, selecciona **Allow users to filter games by category and publisher**.
7. Pulsa <kbd>C</kbd> para añadir la incidencia al prompt y volver a la pestaña **Session**.

El prompt empezará con `#7` (o un número parecido). El prefijo `#` añade al contexto una incidencia o PR de GitHub.

## Planifica el filtrado

1. Pulsa <kbd>Shift</kbd>+<kbd>Tab</kbd> para cambiar a Plan y comprueba que el indicador debajo del prompt muestra **Plan**.
2. Después de la referencia a la incidencia, escribe:

   ```plaintext
   Create a plan for implementing this feature.
   ```

3. Responde a las preguntas de seguimiento según cómo quieras que funcione el filtrado.
4. Cuando el plan esté listo, pulsa <kbd>Control</kbd>+<kbd>E</kbd> (Mac) o <kbd>Ctrl</kbd>+<kbd>E</kbd> (Windows/Linux) para ampliarlo.
5. Revisa el plan y pide cambios si no refleja tus decisiones.

## Aprueba Autopilot

1. Selecciona **Accept plan and build on autopilot (recommended)** o la opción equivalente de tu versión.
2. Confirma que el indicador de modo muestra **Autopilot**.
3. Observa cómo Copilot sigue el plan, genera código y ejecuta pruebas.

> [!NOTE]
> Al aprobar el plan, la implementación puede empezar inmediatamente. Revísalo primero. Si Copilot informa de dependencias ausentes o conflictos de puerto, resuelve el problema de configuración antes de dar por completas las comprobaciones.

## Revisa y verifica la implementación

1. Pulsa <kbd>Shift</kbd>+<kbd>Tab</kbd> para volver a **Interactive**.
2. Introduce `/diff` y revisa la implementación del filtrado y las pruebas.
3. Compara los cambios con la incidencia y las decisiones que tomaste al planificar.
4. Pulsa <kbd>Esc</kbd> para salir de la vista del diff.
5. Revisa los resultados de las comprobaciones del proyecto y pide a Copilot que corrija los errores.

## Prueba la nueva funcionalidad

1. Pide a Copilot que inicie la aplicación:

   ```plaintext
   Start the app so I can try the filtering feature in my browser. Tell me the URL and leave the server running.
   ```

2. Cuando Codespaces indique que el puerto `4321` está disponible, selecciona **Open in Browser**.
3. Prueba los filtros de categoría y editorial, así como las combinaciones acordadas en el plan.
4. Comprueba que las opciones de restablecimiento y los resultados vacíos coincidan con la incidencia y tus decisiones.
5. Vuelve al Codespace y pide a Copilot que detenga el servidor de desarrollo.

## Resumen y siguientes pasos

Has utilizado distintos modos de conversación para crear y revisar una funcionalidad. Has partido de una incidencia, definido los requisitos con Plan, implementado con Autopilot, revisado el código y validado la funcionalidad en un navegador reenviado.

A continuación, profundizarás en cómo se genera el código y cómo seguir los estándares documentados mediante [instrucciones personalizadas][next-lesson].

## Recursos

- [Autopilot en GitHub Copilot CLI][autopilot]
- [Referencia de comandos de Copilot CLI][cli-reference]

[autopilot]: https://docs.github.com/copilot/concepts/agents/copilot-cli/autopilot
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[previous-lesson]: ../2-add-star-rating/
[next-lesson]: ../4-custom-instructions/
