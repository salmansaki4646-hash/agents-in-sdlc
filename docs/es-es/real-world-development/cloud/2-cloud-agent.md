---
title: "Ejercicio 2 - Agente de GitHub Copilot en la nube"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← Lección anterior: Instrucciones personalizadas][previous-lesson] |
|:--|

Probablemente hay muy pocas organizaciones, si las hay, que no tengan problemas con la deuda técnica. Puede tratarse de problemas de seguridad sin resolver, código heredado que requiere actualizaciones o solicitudes de funciones que llevan mucho tiempo aparcadas en el backlog porque no había tiempo para implementarlas. El agente de GitHub Copilot en la nube está diseñado para realizar tareas como actualizar código y añadir funcionalidades de forma completamente autónoma. Cuando termina su trabajo, genera una solicitud de incorporación de cambios en borrador que puede revisar una persona desarrolladora. Esto permite delegar tareas tediosas y acelerar el proceso de desarrollo, a la vez que libera a las personas desarrolladoras para que puedan centrarse en cuestiones de mayor alcance.

Explorarás los siguientes aspectos con el agente de GitHub Copilot en la nube:

- personalizar el entorno para generar código;
- garantizar que las operaciones se realizan de forma segura;
- la importancia de definir bien el alcance de las incidencias;
- asignar incidencias a Copilot.

## Escenarios

Tailspin Toys quiere resolver parte de su deuda técnica. Las personas contratistas que crearon inicialmente la primera versión del sitio dejaron la documentación en un estado poco adecuado; de hecho, apenas existe. Como primer paso, quieren añadir comentarios de documentación TSDoc a todas las funciones exportadas de la aplicación.

Además, el equipo de diseño quiere mejorar el descubrimiento de juegos. Quiere que la página de detalles de cada juego muestre juegos relacionados —otros títulos de la misma categoría— para que las personas puedan seguir navegando. Todavía no necesitan una implementación pulida: solo quieren algo que puedan utilizar para realizar pruebas de aceptación de la experiencia de usuario. Esta funcionalidad es actualmente un bloqueo, aunque existen otras incidencias de prioridad más alta.

Ambos son ejemplos de tareas que pueden quedar aplazadas fácilmente y que son adecuadas para asignar al agente de GitHub Copilot en la nube. Este podrá trabajar en ellas de forma asíncrona, permitiendo que el desarrollador se centre en otras tareas y vuelva después para revisar el trabajo de Copilot y comprobar que todo sea correcto.

## Presentación del agente de GitHub Copilot en la nube

El [agente de GitHub Copilot en la nube](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent#overview-of-copilot-cloud-agent-formerly-copilot-coding-agent) puede realizar tareas en segundo plano, de manera muy similar a una persona desarrolladora. Y, al igual que en el trabajo con una persona, esto puede hacerse de varias formas, entre ellas [asignando una incidencia de GitHub a Copilot](https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions). Una vez asignada, Copilot crea una solicitud de incorporación de cambios en borrador para seguir el progreso, prepara un entorno y comienza a trabajar en la tarea. Puedes consultar la sesión de Copilot mientras está en curso o después de haber terminado. Cuando la solución esté lista para tu revisión, te mencionará en la solicitud de incorporación de cambios.

## La importancia de unas instrucciones con un alcance claro

No hay magia en GitHub Copilot: no puedes omitir el razonamiento. Incluso las operaciones aparentemente sencillas adquieren complejidad al examinar sus detalles, por lo que [conviene prestar atención al modo de delimitar las tareas para el agente de GitHub Copilot en la nube][cloud-agent-best-practices]. Trátalo como a un compañero de programación basado en IA: trabaja por etapas, aprende, experimenta y adapta el enfoque sobre la marcha. Los fundamentos del desarrollo de software no cambian por la incorporación de la IA generativa.

## Instrucciones personalizadas de este repositorio

Los ejercicios anteriores han presentado las instrucciones personalizadas y cómo orientan a Copilot. Si ya has realizado el ejercicio práctico de instrucciones personalizadas, habrás visto `.github/copilot-instructions.md` en acción; si no, este es un buen momento para echarle un vistazo rápido. Antes de asignar trabajo al agente de GitHub Copilot en la nube, revisa los archivos de instrucciones incluidos en el repositorio en modo solo lectura para identificar después sus efectos.

Abre los siguientes archivos en la interfaz web de GitHub de tu repositorio o en un codespace si ya tienes uno en ejecución:

- `.github/copilot-instructions.md`: revisa la sección **Code standards**, especialmente las expectativas relacionadas con las convenciones de TypeScript y los comentarios de documentación TSDoc.
- `.github/instructions/unit-tests.instructions.md`: observa el frontmatter `applyTo`, que limita estas instrucciones a los archivos que cumplen `**/*.test.ts`.

Cuando asignes la incidencia `Code lacks documentation` al agente en la nube en la siguiente sección, observa en la solicitud de incorporación de cambios los comentarios TSDoc, las convenciones de TypeScript y los encabezados de los archivos. Todas estas características proceden de los archivos de instrucciones. Volveremos a señalarlo cuando revisemos solicitudes de incorporación de cambios en un ejercicio posterior.

## Configuración del entorno de desarrollo para el agente de GitHub Copilot en la nube

Crear código, independientemente de quién participe, suele requerir un entorno específico y scripts de configuración que deben ejecutarse para asegurar que todo esté en buen estado. Lo mismo ocurre al asignar tareas a Copilot, que realiza el trabajo de una manera similar a una persona ingeniera de software.

El agente en la nube utiliza [GitHub Actions][github-actions] como entorno para realizar su trabajo. Puedes personalizarlo creando un [flujo de configuración especial][setup-workflow] configurado en `.github/workflows/copilot-setup-steps.yml`, que se ejecutará antes de que Copilot empiece a trabajar. Así puede acceder a las herramientas de desarrollo y las dependencias necesarias. El laboratorio ya lo tiene preconfigurado para simplificar el flujo y facilitar esta oportunidad de aprendizaje. Garantiza que Copilot tenga acceso a Node.js, las dependencias del proyecto, los binarios de navegador para las pruebas de extremo a extremo y la base de datos SQLite migrada y cargada con datos para la aplicación Astro única:

```yaml
name: "Copilot Setup Steps"

# Permite probar los pasos de configuración desde la pestaña Actions del repositorio
on: workflow_dispatch

env:
  ASTRO_TELEMETRY_DISABLED: "1"

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    # Concede solo los permisos mínimos necesarios para tus pasos. Copilot recibirá su propio token para sus operaciones.
    permissions:
      # Si deseas clonar el repositorio dentro de los pasos de configuración, por ejemplo para instalar dependencias, necesitarás el permiso `contents: read`. Si no clonas el repositorio en estos pasos, Copilot lo hará automáticamente después de completarlos.
      contents: read
    steps:
      - name: Checkout code
        uses: actions/checkout@v5

      # Configuración del frontend / aplicación: toda la aplicación es ahora Astro + Drizzle/libSQL
      - name: Set up Node.js
        uses: actions/setup-node@v6
        with:
          node-version: "lts/*"
          cache: "npm"
          cache-dependency-path: "./package-lock.json"

      - name: Install JavaScript dependencies
        run: npm ci

      - name: Install Playwright browsers
        run: npx playwright install --with-deps chromium

      # Migra y carga la base de datos SQLite local para que las compilaciones y pruebas tengan datos.
      - name: Set up the database
        run: npm run db:setup
```

Tiene el aspecto de cualquier otro archivo de flujo de trabajo de GitHub, pero contiene algunos puntos clave:

- Contiene un único trabajo llamado `copilot-setup-steps`. GitHub Actions ejecuta este trabajo antes de que Copilot empiece a trabajar en la solicitud de incorporación de cambios.
- Observa el activador `workflow_dispatch`, que permite ejecutar el flujo de trabajo manualmente desde la pestaña **Actions** del repositorio. Esto resulta útil para comprobar que el flujo funciona correctamente sin esperar a que lo ejecute Copilot.

## Añadir documentación

Aunque todo el mundo comprende la importancia de la documentación, la mayoría de los proyectos tienen información desactualizada o carecen de ella por completo. Este es el tipo de deuda técnica que suele quedar sin abordar, lo que reduce la productividad y dificulta mantener el código o incorporar a nuevas personas al equipo. Por suerte, Copilot destaca a la hora de crear documentación, y esta es una incidencia perfecta para asignar al agente de GitHub Copilot en la nube. Trabajará en segundo plano para generar la documentación necesaria. En un ejercicio posterior volverás para revisar su trabajo.

1. Navega hasta tu repositorio en github.com en una pestaña nueva del navegador.
2. Selecciona la pestaña **Issues**.
3. Selecciona **New issue** para abrir el diálogo de creación de una incidencia.
4. Selecciona **Blank issue** para crear una incidencia nueva.
5. Establece el **Title** como `Code lacks documentation`.
6. Establece el **Description** con el siguiente texto:

   ```plaintext
   Our organization has a requirement that functions and methods include TSDoc doc comments where helpful. Unfortunately, recent updates haven't followed this standard. We need to update the existing code to ensure doc comments are included where they clarify behavior.
   ```

7. Selecciona **Create** para crear la incidencia.
8. En el panel derecho, selecciona **Assign to Copilot** para abrir el diálogo de asignación.

   ![Asignar Copilot a una incidencia](../../../_images/shared-assign-copilot.png)

9. Selecciona **Assign**.

   ![Detalles de la asignación a Copilot](../../../_images/ex4-assign-copilot-details.png)

10. Selecciona la pestaña **Pull Requests**.
11. Abre la solicitud de incorporación de cambios recién generada, cuyo título será similar a `[WIP]: Code lacks documentation`. Si no aparece ninguna solicitud nueva en la lista, espera uno o dos minutos y actualiza la ventana del navegador.
12. Después de unos minutos, deberías ver que Copilot ha creado una lista de tareas.

> [!NOTE]
> La lista de tareas de Copilot puede tardar varios minutos en aparecer en la solicitud. Copilot está creando su entorno (ejecutando el flujo destacado anteriormente), analizando el proyecto y determinando el mejor enfoque para resolver el problema.

13. Revisa la lista y las tareas que Copilot va a completar.
14. Desplázate por la cronología de la solicitud y deberías ver una actualización que indique que Copilot ha comenzado a trabajar en la incidencia.
15. Selecciona el botón **View session**.

   ![Vista de la sesión de Copilot](../../../_images/ex4-view-session.png)

> [!CAUTION]
> Puede que tengas que actualizar la ventana para ver el indicador actualizado.

16. Observa que puedes desplazarte por la sesión en directo y ver cómo Copilot está resolviendo el problema: explora el código y comprende su estado, se detiene a reflexionar y decide el plan adecuado y, además, crea código.

Este proceso probablemente tardará varios minutos. Uno de los principales objetivos del agente de GitHub Copilot en la nube es permitirle realizar tareas de forma asíncrona y liberarnos para centrarnos en otros asuntos. Aprovecharemos esa función asignando otra tarea al agente y dirigiendo nuestra atención a escribir código para añadir funcionalidades a nuestra aplicación.

## Añadir una sección de juegos relacionados a la página de detalles

Como ya se ha señalado, una de las grandes ventajas del agente de GitHub Copilot en la nube es la capacidad de dividir el trabajo: puedes centrarte en un conjunto de tareas mientras él se ocupa de otro. Aunque añadir una sección de juegos relacionados para el equipo de diseño podría no llevar mucho tiempo, es tiempo que podría emplearse en otras tareas. Asignémosla al agente de GitHub Copilot en la nube.

1. Vuelve a tu repositorio en github.com.
2. Selecciona la pestaña **Issues**.
3. Selecciona **New issue** para abrir el diálogo de creación de una incidencia.
4. Selecciona **Blank issue** para utilizar la plantilla en blanco.
5. Establece el **Title** como `Show related games on the game details page`.
6. Establece el **Description** con el siguiente texto:

   ```markdown
   We want to help people discover more games by showing related games on each game's details page. The design team wants to explore the UX and do some acceptance testing. Our requirements are:

   - Add a data-access helper in `src/lib/` that returns other games in the same category as a given game, excluding that game
   - Show a "Related games" section on the game details page that uses the helper
   - Handle the case where a game has no related games
   - There should be unit tests created for the new helper
   - Before creating the PR, ensure all tests pass
   ```

7. Selecciona **Create** para crear la incidencia.
8. En el panel derecho, selecciona **Assign to Copilot** para abrir el diálogo de asignación.

   ![Asignar Copilot a una incidencia](../../../_images/shared-assign-copilot.png)

9. Selecciona **Assign**.

Poco después, deberías ver 👀 en el primer comentario de la incidencia, lo que indica que Copilot está trabajando en ella.

![Copilot utiliza el emoji de ojos para indicar que está trabajando en la incidencia](../../../_images/ex4-issue-eyes-emoji.png)

Copilot está trabajando con diligencia en tu segunda solicitud. El agente de GitHub Copilot en la nube funciona de manera similar a una persona ingeniera de software, por lo que no necesitas supervisarlo continuamente; puedes revisarlo una vez terminado. Dirijamos ahora nuestra atención a crear y utilizar agentes personalizados.

## Resumen y siguientes pasos

Esta lección ha explorado el [agente de GitHub Copilot en la nube][copilot-agents]. Con el agente en la nube puedes asignar incidencias a Copilot para que las realice de forma asíncrona. Puedes utilizarlo para abordar deuda técnica, crear nuevas funciones o migrar código de un framework a otro.

Has explorado estos conceptos:

- personalizar el entorno para generar código;
- garantizar que las operaciones se realizan de forma segura;
- la importancia de definir claramente el alcance de las incidencias;
- asignar incidencias a Copilot.

Mientras el agente en la nube trabaja diligentemente en segundo plano, podemos dirigir nuestra atención a crear y utilizar agentes personalizados. [El agente de GitHub Copilot en la nube también puede utilizar servidores MCP][cloud-agent-mcp] y dispone de instrucciones personalizadas, que hemos explorado en módulos anteriores.

## Recursos

- [Acerca del agente de GitHub Copilot en la nube][copilot-agents]
- [Asignar incidencias de GitHub a Copilot][assign-issue]
- [Buenas prácticas para el flujo de configuración del agente en la nube][cloud-agent-best-practices]

| [Siguiente lección: Agentes personalizados →][next-lesson] |
|--:|

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[cloud-agent-mcp]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/extend-cloud-agent-with-mcp
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[github-actions]: https://docs.github.com/actions
