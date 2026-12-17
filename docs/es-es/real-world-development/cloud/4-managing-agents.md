---
title: "Ejercicio 4 - Supervisar y gestionar agentes"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

En los últimos ejercicios pediste al agente de GitHub Copilot en la nube que asumiera tres tareas independientes centradas en mejorar la experiencia de usuario y añadir funcionalidades. Aunque el agente está diseñado para trabajar de forma asíncrona y autónoma, sigue siendo importante supervisar estas tareas.

Tienes varias herramientas disponibles para gestionar las tareas asignadas al agente en la nube, incluida [la página de agentes][agents-page] de GitHub.com. Desde este centro de control puedes ver todas las tareas de agentes que tienen solicitudes de incorporación de cambios abiertas. Puedes explorar las operaciones realizadas e incluso dirigir una sesión en curso para orientar su trabajo.

En esta lección:

- explorarás la página de agentes para supervisar las tareas del agente en la nube;
- dirigirás una sesión en curso para solicitar una funcionalidad adicional.

## Escenario

Después de pedir al agente que cree un modo de alto contraste, el equipo se dio cuenta de que sería conveniente añadir también un modo claro. Como ya se estaba actualizando el estilo del sitio y añadiendo controles, parecía lógico incluir ambas funcionalidades. Quieres dirigir el trabajo del agente para que añada el modo claro además del de alto contraste.

## Revisa las tareas del agente de GitHub Copilot en la nube

Veamos el estado actual de todas las tareas asignadas al agente de GitHub Copilot en la nube.

1. Navega hasta la [página de agentes de Copilot](https://github.com/copilot/agents).
2. Observa la lista de tareas, tanto en el panel principal como en el lateral. Deberías ver las tareas que has asignado a Copilot, entre ellas:
   - actualizar la documentación del código;
   - generar API para modificar juegos;
   - añadir un modo de alto contraste al sitio web.
3. Selecciona una de las tareas en ejecución. Revisa las tareas realizadas por Copilot, que pueden incluir:
   - extraer el código del repositorio;
   - crear el entorno de trabajo de Copilot;
   - configurar servidores MCP;
   - ejecutar distintos pasos para completar la tarea asignada.

> [!NOTE]
> Los pasos exactos varían según el estado del trabajo de Copilot y el enfoque que haya adoptado.

4. También observa el panel de solicitudes de incorporación de cambios que aparece a la derecha. Desde él puedes ver la solicitud y los archivos modificados para una supervisión adicional.

## Dirige el agente en la nube

Ahora que has visto las tareas activas, pide a Copilot que incluya el modo claro mientras trabaja en el modo de alto contraste.

1. Selecciona la sesión relacionada con el modo de alto contraste. El título exacto variará según el nombre utilizado por Copilot y el estado actual del trabajo.

   ![Sesión de accesibilidad en el centro de control](../../../_images/ex6-accessibility-session.png)

2. Observa la sesión durante unos minutos, hasta que indique que ha terminado la configuración y ha comenzado a trabajar. Verás mensajes similares a los que aparecen a continuación.
3. En el diálogo **Steer active session while Copilot is working**, añade el siguiente prompt:

   ```plaintext
   While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
   ```

   ![Captura de una tarea del agente en la nube con el diálogo para dirigir la sesión activa resaltado](../../../_images/ex6-steer-cloud-agent-task.png)

4. Pulsa <kbd>Enter</kbd> para enviar el prompt.
5. Observa cómo Copilot reconoce el prompt y lo incorpora a su flujo de trabajo.

## Deja que Copilot haga su trabajo

Como antes, Copilot empezará a trabajar en la tarea actualizada. Incorporará la nueva solicitud a su flujo después de completar el paso concreto en el que estuviera trabajando cuando enviaste el mensaje.

Como en ocasiones anteriores, este proceso tardará varios minutos. Es un buen momento para hacer una pausa y reflexionar sobre todo lo aprendido y explorado hasta ahora.

## Resumen y siguientes pasos

Esta lección ha explorado la página de agentes de Copilot, tu centro principal para supervisar y dirigir las tareas del agente de GitHub Copilot en la nube. Desde este centro de control puedes seguir todas las tareas activas y completadas, revisar el trabajo realizado e incluso redirigir tareas en curso para ajustar su alcance o aportar indicaciones adicionales.

Has explorado estos conceptos:

- el centro de control y la página de agentes para supervisar las tareas del agente en la nube;
- la redirección de una sesión en curso para solicitar una funcionalidad adicional.

Mientras Copilot termina de implementar las funciones de accesibilidad, podemos pasar a [iterar sobre las solicitudes de incorporación de cambios que ha creado][next-lesson].

## Recursos

- [Página de agentes de Copilot][agents-page]
- [Acerca de los agentes personalizados][custom-agents]

---

| [← Lección anterior: Agentes personalizados][previous-lesson] | [Siguiente lección: Iterar sobre el trabajo de Copilot →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
