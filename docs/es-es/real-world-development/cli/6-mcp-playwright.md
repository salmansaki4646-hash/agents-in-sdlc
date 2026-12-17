---
title: "Lección 6 - Validar la funcionalidad con MCP de Playwright"
description: "Inspecciona o configura Playwright MCP en Copilot CLI y úsalo para explorar el filtrado en un navegador."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Escribir código es solo una parte del trabajo: también hay que trabajar con datos y servicios externos, y permitir que Copilot use otras herramientas. Los servidores MCP amplían las capacidades integradas en Copilot CLI.

En esta lección conocerás Model Context Protocol (MCP), añadirás el servidor MCP de Playwright si todavía no está disponible y pedirás al agente que explore la funcionalidad de filtrado desde un navegador.

## Escenario

Las pruebas unitarias y end-to-end son importantes, pero para validar una actualización de interfaz hay que interactuar con ella. Quieres que Copilot utilice el sitio como lo haría una persona y compruebe que los cambios se comportan como se espera.

## ¿Qué es Model Context Protocol (MCP)?

[Model Context Protocol (MCP)][mcp-blog-post] permite que los agentes de IA se comuniquen con herramientas y servicios externos en tiempo real, accedan a información actualizada y realicen acciones en tu nombre. Un servidor MCP actúa como puente y proporciona un conjunto de herramientas y recursos.

- **[Servidor MCP de GitHub][github-mcp]**: proporciona API para gestionar repositorios, incidencias y solicitudes de incorporación de cambios.
- **[Servidor MCP de Playwright][playwright-mcp-server]**: ofrece automatización del navegador.

GitHub aloja un [registro MCP][mcp-registry] para facilitar el descubrimiento y las contribuciones.

> [!CAUTION]
> Trata los servidores MCP como cualquier otra dependencia. Antes de usar uno, revisa su código fuente, comprueba quién lo publica y valora las implicaciones de seguridad.

## Añade el servidor MCP de Playwright

Si Playwright MCP ya está configurado en Copilot CLI, omite estos pasos.

1. En el codespace, abre Copilot CLI y escribe:

   ```plaintext
   /mcp add
   ```

2. Escribe `playwright` como nombre y pulsa <kbd>Tab</kbd>.
3. Selecciona **STDIO** como tipo de servidor, pulsa <kbd>Tab</kbd> y pega el siguiente comando:

   ```plaintext
   npx -y @playwright/mcp@latest --headless --no-sandbox
   ```

4. Pulsa <kbd>Control</kbd>+<kbd>S</kbd> (Mac) o <kbd>Ctrl</kbd>+<kbd>S</kbd> (Windows/Linux) para guardar el servidor MCP.
5. Pulsa <kbd>Esc</kbd> para salir del diálogo.

## Pide a Copilot que explore la funcionalidad con Playwright

Ya has comprobado manualmente que la funcionalidad funciona. Ahora pide a Copilot que use el servidor MCP de Playwright:

```plaintext
Start the app and use Playwright MCP to check filtering against the issue and our plan. Tell me what works and what doesn't, without making changes. Stop the server you started when you're done.
```

Copilot suele detectar automáticamente que debe utilizar el servidor MCP; aun así, especificarlo en el prompt ayuda a orientar la tarea.

1. Observa los pasos que ejecuta Copilot en el navegador.
2. Lee el informe y comprueba que todo se comporta como esperas.

Copilot iniciará el servidor, interactuará con el sitio mediante Playwright, detendrá el servidor y te proporcionará un informe. Pídele que no haga cambios en la implementación durante esta comprobación.

## Resumen y siguientes pasos

Has utilizado MCP para explorar la funcionalidad en un navegador real desde Copilot CLI. Si el servidor no estaba configurado, lo has añadido; después has pedido al agente que pruebe el filtrado. A continuación, [crearás un agente QA personalizado][next-lesson] que combinará la habilidad de comprobaciones y las herramientas del navegador.

## Recursos

- [Qué es MCP y por qué todo el mundo habla de ello][mcp-blog-post]
- [Servidor MCP de Playwright de Microsoft][playwright-mcp-server]
- [Añadir servidores MCP a Copilot CLI][add-mcp]

[previous-lesson]: ../5-agent-skills/
[next-lesson]: ../7-qa-agent/
[mcp-blog-post]: https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/
[playwright-mcp-server]: https://github.com/microsoft/playwright-mcp
[github-mcp]: https://github.com/github/github-mcp-server
[mcp-registry]: https://github.com/mcp
[add-mcp]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-mcp-servers
