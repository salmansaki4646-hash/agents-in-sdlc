---
title: "Ejercicio 3 - Prueba tu funcionalidad con el servidor MCP de Playwright"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← Lección anterior: Modo de agente][previous-lesson] · [Siguiente lección: Agentes personalizados →][next-lesson]

Ya has creado la funcionalidad de filtrado con el modo de agente. Antes de abrir una solicitud de incorporación de cambios, debes confirmar que realmente funciona en el navegador. En lugar de recorrer la aplicación manualmente, conectarás el **servidor MCP de Playwright** y permitirás que Copilot controle un navegador real para probar la funcionalidad. Después, publicarás la rama y abrirás la solicitud.

En este ejercicio:

- aprenderás qué es Model Context Protocol (MCP) y cómo los servidores MCP amplían Copilot con nuevas herramientas;
- añadirás el servidor MCP de Playwright al espacio de trabajo;
- pedirás a Copilot que lo utilice para probar manualmente el filtrado en un navegador;
- publicarás la rama y abrirás una solicitud de incorporación de cambios para el trabajo de filtrado.

## ¿Qué es Model Context Protocol (MCP)?

El modo de agente es mucho más potente cuando puede acceder a recursos fuera del editor. [Model Context Protocol (MCP)](https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/) es la forma estándar que utiliza Copilot para comunicarse con herramientas y servicios externos.

Los agentes utilizan MCP para comunicarse con herramientas y servicios externos en tiempo real. Así pueden acceder a información actualizada mediante recursos y realizar acciones en tu nombre mediante herramientas.

Estas herramientas y recursos se acceden a través de un servidor MCP, que actúa como puente entre el agente de IA y los servicios externos. Cada servidor representa un conjunto distinto de herramientas y recursos que el agente puede utilizar.

![Diagrama del modo de agente y su interacción con el contexto, el modelo de lenguaje y las herramientas, incluidas las que proporcionan los servidores MCP y las extensiones de VS Code](../../../_images/ex1-mcp-diagram.png)

- **[Servidor MCP de GitHub](https://github.com/github/github-mcp-server)**: proporciona acceso a API para gestionar repositorios, incidencias y solicitudes de incorporación de cambios.
- **[Servidor MCP de Playwright](https://github.com/microsoft/playwright-mcp)**: permite automatizar el navegador, navegar por páginas, rellenar formularios y seleccionar botones.

GitHub aloja un [registro MCP](https://github.com/mcp). Trata los servidores MCP como cualquier otra dependencia: revisa el código fuente, comprueba quién lo publica y valora las implicaciones de seguridad. Utiliza solo servidores de confianza y limita su acceso a datos u operaciones sensibles.

> [!CAUTION]
> En cuanto a seguridad, trata los servidores MCP como cualquier otra dependencia del proyecto. Antes de utilizarlos, revisa su código fuente, verifica quién los publica y considera las implicaciones de seguridad. Utiliza solo servidores de confianza y limita cuidadosamente el acceso a recursos u operaciones sensibles.

## Revisa la configuración de MCP

El archivo `.vscode/mcp.json` configura los servidores MCP disponibles en el espacio de trabajo. Abre el archivo y comprueba que ya incluye este servidor de GitHub:

1. Abre `.vscode/mcp.json` en tu codespace.
2. Deberías ver el servidor `github` ya configurado:

```json
{
  "servers": {
    "github": {
      "type": "http",
      "url": "https://api.githubcopilot.com/mcp/"
    }
  }
}
```

Esta entrada viene con la plantilla; por eso Copilot pudo leer el backlog en el ejercicio anterior. Utiliza el [servidor MCP remoto de GitHub][remote-github-mcp-server], por lo que no hay que instalar nada localmente: VS Code se conecta mediante HTTP y la primera vez que Copilot utiliza una de sus herramientas te pedirá autenticarte en GitHub.

## Añade el servidor MCP de Playwright

Añade una entrada `playwright` junto a `github` en `.vscode/mcp.json`:

```json
{
  "servers": {
    "github": {
      "type": "http",
      "url": "https://api.githubcopilot.com/mcp/"
    },
    "playwright": {
      "command": "npx",
      "args": ["@playwright/mcp@latest", "--headless"]
    }
  }
}
```

Guarda el archivo. A diferencia del servidor remoto de GitHub, Playwright es local: VS Code lo inicia con `npx @playwright/mcp@latest`. La opción `--headless` permite ejecutar el navegador sin una ventana visible, como requiere un codespace.

> [!NOTE]
> Tailspin Toys ya utiliza Playwright para las pruebas end-to-end, así que el navegador suele estar instalado. Si falta, pide a Copilot que ejecute `npx playwright install chromium`.

## Inicia y autoriza el servidor

VS Code inicia los servidores MCP cuando se necesitan. En `.vscode/mcp.json`, selecciona **Start** sobre la entrada `playwright`. Si VS Code pregunta si confías en el servidor, revisa la configuración y autorízala si corresponde. Este paso es opcional: VS Code también puede iniciarlo cuando Copilot necesite sus herramientas.

## Prueba el filtrado

El [servidor MCP de Playwright][playwright-mcp-server] proporciona a Copilot un navegador real que puede controlar. En lugar de recorrer la aplicación tú mismo para comprobar el trabajo, el agente puede abrir una página, navegar, aplicar filtros y devolver los resultados. Es la forma más rápida de confirmar que una funcionalidad se comporta como esperas sin salir de la conversación.

Internamente, el servidor trabaja a partir del [árbol de accesibilidad][playwright-mcp-server] de la página, no de capturas de pantalla. Esto permite razonar sobre elementos estructurados y etiquetados, como botones, enlaces y elementos de lista, del mismo modo que lo haría una tecnología de asistencia. Por ello, una comprobación funcional también supone una revisión básica de accesibilidad.

Con el servidor conectado y la aplicación en ejecución, pide a Copilot que:

```text
Using the Playwright MCP server, open a browser to the running app at http://localhost:4321 and verify the new game filtering feature:

1. Go to the games page and note how many games are listed.
2. Apply a category filter and confirm the list updates to only show games in that category.
3. Clear it, then apply a publisher filter and confirm the list updates to that publisher.
4. Combine a category and a publisher filter and confirm the results respect both.

Report what you observe at each step, and call out anything that does not behave as expected.
```

Compara el resumen con los criterios de aceptación de la incidencia. Si algo no funciona, pide aclaraciones o correcciones antes de abrir la PR.

> [!NOTE]
> La aplicación debe estar disponible en `http://localhost:4321`. Si has detenido el servidor, vuelve a iniciarlo. La primera vez, Playwright puede necesitar descargar un navegador; si falta, ejecuta `npx playwright install chromium`.

[playwright-mcp-server]: https://github.com/microsoft/playwright-mcp

## Publica la rama y crea una solicitud de incorporación de cambios

1. Abre **Source Control** en el codespace y revisa los cambios de Copilot.
2. Prepara los cambios con el icono **+** y genera un mensaje de confirmación con **Sparkle**.
3. Selecciona **Publish** para enviar la rama al repositorio.
4. En Copilot Chat, inicia una conversación nueva, selecciona **Agent** y pide:

   ```plaintext
   Find the issue in the repo related to filtering by category and publisher. Create a new pull request for the current branch, and associate it with the correct issue.
   ```

5. Si es necesario, selecciona **Continue** para permitir las operaciones. Revisa la PR creada, pero todavía no la combines.

## Resumen y siguientes pasos

¡Enhorabuena! En este ejercicio has:

- aprendido qué es Model Context Protocol (MCP) y cómo los servidores MCP amplían Copilot con nuevas herramientas;
- añadido el servidor MCP de Playwright al espacio de trabajo;
- utilizado el servidor para probar manualmente la funcionalidad de filtrado en un navegador antes de entregarla;
- publicado la rama y abierto una solicitud de incorporación de cambios.

Has utilizado un servidor MCP para probar una funcionalidad. MCP es solo una forma de ampliar Copilot. A continuación, [crearás un agente personalizado][next-lesson] para agilizar tareas concretas, como las revisiones de accesibilidad.

## Recursos

- [Qué es MCP y por qué todo el mundo habla de ello][mcp-blog-post]
- [Servidor MCP de Playwright de Microsoft][playwright-mcp-server]
- [Servidor MCP de GitHub][github-mcp-server]
- [Registro MCP de GitHub][mcp-registry]
- [Servidores MCP en VS Code][vscode-mcp-config]

[previous-lesson]: ../2-agent-mode/
[next-lesson]: ../4-custom-agents/
[mcp-blog-post]: https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/
[github-mcp-server]: https://github.com/github/github-mcp-server
[mcp-registry]: https://github.com/mcp
[remote-github-mcp-server]: https://github.blog/changelog/2025-06-12-remote-github-mcp-server-is-now-available-in-public-preview/
[vscode-mcp-config]: https://code.visualstudio.com/docs/agents/reference/mcp-configuration
