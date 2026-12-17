---
title: "Ejercicio 2 - Añadir funcionalidades con el modo de agente de Copilot"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

Incluso las actualizaciones más sencillas de una aplicación suelen requerir cambios en varios archivos y operaciones como ejecutar pruebas. Como persona desarrolladora, el flujo habitual consiste en localizar los archivos necesarios, realizar los cambios, ejecutar las pruebas, depurar, averiguar qué archivo se ha olvidado y aplicar otra actualización. La lista continúa.

Aquí es donde entra en juego el modo de agente de Copilot.

El modo de agente está diseñado para actuar con mayor autonomía en el IDE. Se comporta de forma parecida a una persona desarrolladora: empieza explorando la estructura del proyecto, realiza las actualizaciones necesarias, ejecuta tareas como las pruebas y corrige automáticamente los errores detectados. Ahora explorarás cómo utilizar el modo de agente para incorporar una nueva funcionalidad al sitio.

> [!NOTE]
> Aunque los nombres sean similares, el modo de agente y el agente en la nube están diseñados para experiencias diferentes. El modo de agente realiza las tareas en el IDE, lo que permite ciclos rápidos de respuesta e interacción. El agente en la nube está diseñado como compañero de programación y trabaja de forma asíncrona, como un miembro del equipo, interactuando mediante incidencias y solicitudes de incorporación de cambios.

En este ejercicio aprenderás cómo:

- el modo de agente de Copilot puede explorar el proyecto, identificar los archivos relevantes y realizar cambios coordinados;
- el modo de agente de GitHub Copilot puede implementar nuevas funciones en la interfaz y la capa de datos;
- revisar los cambios y las pruebas generados por el modo de agente antes de combinarlos con el código.

## Escenario

A medida que crece la lista de juegos, quieres permitir que las personas usuarias filtren por categoría y editorial. Ya añadiste un helper de editoriales en el ejercicio anterior y ahora completarás el resto del trabajo de capa de datos, interfaz y pruebas con el modo de agente de Copilot.

## Ejecutar el sitio web de Tailspin Toys

Antes de realizar cambios, vamos a explorar el sitio de Tailspin Toys para comprender su funcionalidad actual.

El sitio es una plataforma de financiación colectiva para juegos de mesa con temática de desarrollo. Permite publicar juegos y mostrar información sobre ellos. Es una única aplicación Astro que representa sus páginas como HTML estático durante la compilación. Las páginas consultan directamente una base de datos SQLite local en el frontmatter mediante Drizzle ORM: no hay una API de backend independiente ni un framework de interfaz del lado del cliente. Los helpers reutilizables de acceso a datos están en `src/lib/`, y la interactividad se añade con un pequeño `<script>` de Astro limitado a su ámbito y las API estándar del DOM.

### Iniciar el sitio web

Para facilitar la ejecución del sitio, se proporciona la tarea `npm run dev`, que inicia el único servidor de desarrollo de Astro. Puedes ejecutarla en tu GitHub Codespace siguiendo estos pasos:

1. Vuelve al codespace. Deberías haber vuelto a `main` después del ejercicio anterior.
2. Abre una nueva ventana de terminal dentro del Codespace pulsando <kbd>Control</kbd>+<kbd>`</kbd> (Mac) o <kbd>Ctrl</kbd>+<kbd>`</kbd> (Windows/Linux).
3. Crea y cambia a una rama nueva para este trabajo de filtrado:

   ```bash
   git checkout main
   git pull
   git checkout -b filtering-vscode
   ```

4. Ejecuta el siguiente comando para iniciar el sitio:

   ```bash
   npm run dev
   ```

   Cuando el servidor de desarrollo de Astro esté preparado, verás un aviso con la URL, similar a este:

   ```bash
   🚀 Tailspin Toys is ready!
      Astro server: http://localhost:4321
      Press Ctrl-C to stop.
   ```

> [!NOTE]
> Si se abre un cuadro de diálogo para abrir una ventana del navegador en `http://localhost:4321`, ciérralo seleccionando la **x**.

5. Abre el sitio manteniendo pulsadas <kbd>Command</kbd> (Mac) o <kbd>Ctrl</kbd> (Windows/Linux) y seleccionando la dirección del servidor Astro `http://localhost:4321` en el terminal.

> [!NOTE]
> Cuando utilizas un codespace, al seleccionar la URL de localhost desde el terminal del Codespace se te redirigirá automáticamente a `https://<nombre-de-tu-codespace>-4321.app.github.dev/`. Este es un túnel privado hacia tu codespace, que ahora aloja el servidor web.

### Explorar el sitio web

Cuando el sitio esté en ejecución, puedes explorar su funcionalidad. Las funciones principales son:

- **Página principal**: muestra una lista de juegos de mesa con títulos, imágenes y descripciones.
- **Página de detalles del juego**: al seleccionar un juego, se abre una página con más información, como título, descripción, editorial y categoría.

## Explorar el backlog con Copilot

> [!TIP]
> **Abre Copilot Chat**
>
> Antes de comenzar los ejercicios siguientes, vuelve al codespace, abre el panel de Copilot Chat y selecciona **New Chat** para iniciar una conversación limpia. El modo y el modelo pueden variar según el ejercicio.

La implementación inicial del sitio funciona, pero queremos mejorarla añadiendo nuevas capacidades. Empecemos por revisar el backlog. Cuando configuraste el proyecto desde la plantilla, se creó automáticamente un backlog de incidencias. Pide a GitHub Copilot que te muestre esas tareas.

1. Selecciona **Agent** en el menú desplegable de agentes de la vista Chat. El agente **Agent** planifica e implementa cambios en varios archivos de forma autónoma, ejecuta comandos de terminal y utiliza herramientas.

   ![Captura del selector de modo en la vista Chat](../../../_images/shared-chat-mode-selector.png)

2. Selecciona **Claude Sonnet 4.5** en la lista de modelos disponibles.

> [!CAUTION]
> Los autores de este taller no indican preferencia por ningún modelo. Durante su creación utilizamos Claude Sonnet 4.5 y, por ello, lo incluimos en las instrucciones. Esperamos que las sugerencias de código sean relativamente coherentes y garanticen una buena experiencia. Sin embargo, como los modelos de lenguaje son probabilísticos, puede que las sugerencias sean diferentes de las indicadas en el taller. Esto es normal y esperable.

> [!NOTE]
> Debido a la naturaleza probabilística de los modelos de lenguaje, Copilot podría utilizar un comando MCP distinto, pero debería poder completar la tarea.

3. Pregunta a Copilot por el backlog enviando el siguiente prompt:

   ```plaintext
   Please show me the backlog of items from my GitHub repository. Help me prioritize them based on those which will be most useful to the user.
   ```

4. Selecciona **Continue** para ejecutar el comando que lista todas las incidencias.
5. Revisa la lista generada.

Observa que Copilot también prioriza las tareas según las que considera más útiles para la persona usuaria.

## Revisar los archivos de instrucciones

Antes de iniciar el agente para generar el código, conviene revisar los archivos de instrucciones que proporcionarás a Copilot como contexto. Utilizarás el archivo de [interfaz de usuario (UI)](https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md), que contiene contexto sobre cómo añadir funcionalidades al sitio.

1. En el codespace, navega hasta `.github/instructions/ui.instructions.md`.
2. Observa la orientación general sobre cómo añadir funcionalidades. Incluye:
   - una descripción de la arquitectura;
   - principios de diseño de componentes, comprobabilidad y accesibilidad;
   - enlaces a instrucciones específicas para distintos tipos de archivo:
     - Astro;
     - Tailwind CSS;
     - Drizzle.

> [!TIP]
> Los archivos de instrucciones permiten hacer referencia a otros archivos de instrucciones y a archivos del proyecto. Las rutas son relativas a la ubicación del archivo de instrucciones, lo que facilita reutilizar contenido y dividir instrucciones complejas en partes más manejables, además de proporcionar ejemplos y plantillas.

## Implementar la funcionalidad de filtrado

Para completar el filtrado se deben realizar al menos tres actualizaciones:

- añadir o perfeccionar la lógica de filtrado restante en la capa de datos (`src/lib/`);
- añadir o actualizar las pruebas del comportamiento de filtrado;
- actualizar la página de listado de juegos para incorporar la interfaz de filtrado.

Además, las pruebas deben ejecutarse y superar sus resultados antes de combinar los cambios. El modo de agente de Copilot puede realizar estas tareas. Vamos a añadir la funcionalidad.

1. Puedes continuar en la conversación actual con Copilot o iniciar una nueva seleccionando **New Chat**.
2. Selecciona **Add Context**, **Instructions** y **ui** como archivo de instrucciones.

   ![Captura de un ejemplo de selección del archivo de instrucciones de UI](../../../_images/ex3-select-instructions-file.png)

3. Comprueba que **Agent** siga seleccionado en el menú desplegable de agentes de la vista Chat.

   ![Captura del selector de modo en la vista Chat](../../../_images/shared-chat-mode-selector.png)

4. Comprueba que **Claude Sonnet 4.5** siga seleccionado como modelo.
5. Pide a Copilot que implemente la funcionalidad basándose en la incidencia relacionada del backlog con el siguiente prompt:

   ```plaintext
   Please update the site to include filtering by publisher and category based on the requirements from the related GitHub issue in the backlog. A publishers helper already exists from the previous exercise, so preserve and refine that work as needed while completing the remaining data-layer, UI, and tests. Ensure all tests are passing before completion. The server is already running, so you do not need to start it up.
   ```

6. Observa cómo Copilot empieza explorando el proyecto y localizando los archivos asociados con la funcionalidad. Deberías verlo localizar los helpers de datos y la interfaz, así como las pruebas. Después, comenzará a modificar los archivos y ejecutar las pruebas.

   ![Captura de Copilot explorando los archivos del proyecto](../../../_images/ex3-agent-mode-explores.png)

> [!NOTE]
> Copilot realizará varias tareas, como explorar el proyecto, modificar archivos y ejecutar pruebas. El proceso puede tardar varios minutos según la complejidad de la tarea y el código. Durante ese proceso pueden aparecer los botones **Keep** y **Undo** en el editor. Al terminar, tendrás un botón **Keep** o **Undo** para todos los cambios, por lo que no necesitas seleccionarlos mientras el trabajo esté en curso.

7. Cuando Copilot te lo solicite, selecciona **Continue** para ejecutar las pruebas.

   ![Captura del diálogo del panel de Copilot Chat para confirmar la ejecución de las pruebas](../../../_images/ex3-agent-mode-run-tests.png)

8. Puede haber pausas o incluso pruebas que fallen temporalmente. Esto es normal. Copilot alterna entre generación de código y pruebas hasta completar la tarea y no detectar errores.

   ![Captura de una sesión completa de Copilot Chat con el modo de agente](../../../_images/ex3-agent-mode-proposed-changes.png)

9. Explora el código generado y busca posibles problemas.

> [!CAUTION]
> Recuerda que siempre es importante revisar el código generado por Copilot o cualquier otra herramienta de IA.

10. Vuelve al navegador con el sitio en ejecución y prueba la nueva funcionalidad.
11. Cuando hayas confirmado que todo funciona y hayas revisado el código, selecciona **Keep** en la ventana de Copilot Chat.

## Resumen y siguientes pasos

¡Enhorabuena! En este ejercicio has explorado cómo utilizar el modo de agente de GitHub Copilot para añadir nuevas capacidades al sitio de Tailspin Toys. Has aprendido cómo:

- el modo de agente de GitHub Copilot puede implementar nuevas funciones en la interfaz y la capa de datos;
- el modo de agente puede explorar el proyecto, identificar los archivos relevantes y realizar cambios coordinados;
- revisar los cambios y las pruebas generados por el modo de agente antes de combinarlos con el código.

Ahora [prueba la funcionalidad con el servidor MCP de Playwright][next-lesson] y abre una solicitud de incorporación de cambios.

### Ejercicio adicional: implementar paginación

A medida que crece la lista de juegos necesitarás habilitar la paginación. Usando las habilidades aprendidas en este ejercicio, pide a Copilot que actualice el sitio para implementar paginación. Considera lo siguiente:

- sigue las buenas prácticas existentes y utiliza los archivos de instrucciones;
- decide si quieres que el usuario pueda seleccionar el tamaño de página o si debe estar fijo;
- proporciona en el prompt la orientación necesaria para obtener la implementación deseada;
- es posible que tengas que iterar con GitHub Copilot, solicitar cambios y aportar contexto. Este es el flujo habitual al trabajar con Copilot.

## Recursos

- [Modos ask, edit y agent de Copilot: qué hacen y cuándo utilizarlos][choose-mode]
- [Modo de agente en VS Code][vs-code-agent-mode]

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
[choose-mode]: https://github.blog/ai-and-ml/github-copilot/copilot-ask-edit-and-agent-modes-what-they-do-and-when-to-use-them/
[vs-code-agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
