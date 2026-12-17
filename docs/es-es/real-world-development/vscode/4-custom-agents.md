---
title: "Ejercicio 4 - Agentes personalizados"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## ¿Qué son los agentes personalizados?

Los [agentes personalizados][custom-agents-concept] de GitHub Copilot son asistentes de IA especializados en tareas o ámbitos concretos del flujo de desarrollo. Se definen mediante archivos Markdown en `.github/agents` o globalmente en `~/.copilot/agents`. Cada archivo tiene frontmatter YAML con, al menos, los campos `name` y `description`, seguido de un prompt que define el comportamiento, la experiencia y las instrucciones del agente.

Existe cierta coincidencia lógica entre los agentes personalizados y las [habilidades de agente][agent-skills-concept]. Ambos se definen principalmente mediante archivos Markdown y indican a una IA cómo realizar operaciones. La diferencia más clara es que un **agente personalizado** es quien realiza el trabajo y las **habilidades** son herramientas.

Un agente personalizado es quien realiza el trabajo, mientras que las [habilidades de agente][agent-skills-concept] son herramientas que puede utilizar. Los agentes tienen su propia ventana de contexto y pueden orquestar habilidades e incluso otros agentes. En este taller, el agente de accesibilidad revisará el sitio según las pautas de accesibilidad y podría utilizar habilidades para gestionar PR o ejecutar pruebas.

> [!NOTE]
> No existe una única forma correcta de crear un agente personalizado. Prueba e itera para encontrar lo que funciona en tu entorno.

[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[agent-skills-concept]: https://docs.github.com/copilot/concepts/agents/about-agent-skills
[wcag]: https://www.w3.org/WAI/standards-guidelines/wcag/

## Escenario

Tailspin Toys quiere que su plataforma de financiación colectiva sea accesible para todo el mundo. Algunos usuarios tienen dificultades para leer el tema oscuro por el bajo contraste entre el texto y el fondo. El equipo de diseño solicita un modo de alto contraste que se pueda activar y desactivar. Utilizarás un agente personalizado para implementar esta función.

En este ejercicio revisarás el agente de accesibilidad existente y lo utilizarás en Copilot Chat.

En este ejercicio:

- revisarás un agente personalizado de accesibilidad existente;
- utilizarás el agente en Copilot Chat para implementar un modo de alto contraste.

## Revisa el agente personalizado de accesibilidad

1. Vuelve al codespace y crea una rama nueva a partir de `main`:

   ```bash
   git checkout main
   git pull
   git checkout -b accessibility-vscode
   ```

2. Abre `.github/agents/accessibility.md` y revisa los campos `name` y `description` del frontmatter.

> [!CAUTION]
> El frontmatter con `name` y `description` es obligatorio para los agentes personalizados.

3. Revisa las responsabilidades, las prácticas de accesibilidad, los ejemplos de HTML, CSS y JavaScript, y los errores habituales.

## Usa el agente personalizado en Copilot Chat

VS Code muestra los agentes personalizados definidos en `.github/agents` en el selector de agentes de Copilot Chat.

> [!TIP]
> **Abre Copilot Chat**
>
> Antes de empezar, vuelve al codespace, abre el panel de Copilot Chat y selecciona **New Chat** para iniciar una conversación limpia. El modo y el modelo pueden variar según el ejercicio.

1. En Copilot Chat, selecciona **Agent** en el menú desplegable si todavía no está seleccionado.

   ![Captura del selector de modo en la vista Chat](../../../_images/shared-chat-mode-selector.png)

2. En el menú desplegable de agentes de la parte inferior, elige **Accessibility agent**.

   ![Selector de agente de Copilot Chat](../../../_images/shared-chat-mode-selector.png)

3. Envía este prompt:

   ```plaintext
   Add a high-contrast mode to the site. There should be a toggle for high contrast which the user can set, and the setting should persist across page reloads using local storage on the browser.
   ```

4. Copilot explorará el proyecto, propondrá cambios y aplicará ediciones a los archivos del proyecto. Cada edición aparecerá dentro del chat, con la ruta del archivo y una diferencia que podrás revisar.
5. Cuando aparezcan las ediciones, el indicador **Files changed** se actualizará para mostrar el conjunto de archivos modificados por el agente.

> [!NOTE]
> El proceso puede tardar varios minutos. Copilot podría actualizar componentes Astro, CSS y pruebas. En la siguiente lección revisarás y dirigirás el trabajo en curso.

## Resumen y siguientes pasos

Este ejercicio ha explorado los [agentes personalizados][custom-agents] de GitHub Copilot, asistentes de IA especializados adaptados a tareas y ámbitos concretos. Los agentes personalizados permiten incorporar la experiencia y los estándares del equipo a agentes reutilizables que orientan a Copilot para realizar determinados tipos de trabajo con mayor eficacia.

Has explorado:

- cómo se definen los agentes personalizados;
- cómo utilizar un agente personalizado en el modo de agente de Copilot Chat.

A continuación, [supervisarás y dirigirás el trabajo del agente][next-lesson]: revisarás los cambios a medida que aparecen y añadirás un control de modo claro a la misma sesión.

## Recursos

- [Acerca de los agentes personalizados][custom-agents]
- [Crear agentes personalizados en el IDE][creating-custom-agents-ide]
- [Agentes personalizados en VS Code][custom-agents-vscode]
- [Configuración de agentes personalizados][custom-agents-config]
- [Agentes personalizados en awesome-copilot][awesome-copilot-agents]

[previous-lesson]: ../3-mcp/
[next-lesson]: ../5-managing-agents/
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[creating-custom-agents-ide]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/create-custom-agents-in-your-ide
[custom-agents-vscode]: https://code.visualstudio.com/docs/copilot/customization/custom-agents
[custom-agents-config]: https://docs.github.com/copilot/reference/custom-agents-configuration
[awesome-copilot-agents]: https://github.com/github/awesome-copilot/tree/main/agents
