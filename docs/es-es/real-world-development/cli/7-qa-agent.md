---
title: "Lección 7 - Crear y utilizar un agente de control de calidad"
description: "Crea un agente QA que combine los requisitos de la incidencia, la habilidad quality-checks y MCP de Playwright."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Has utilizado la habilidad `quality-checks` para ejecutar comprobaciones automatizadas y Playwright MCP para observar el filtrado en un navegador. Ahora reunirás esas capacidades en un agente personalizado con un proceso QA definido.

En esta lección explorarás cómo un agente personalizado utiliza instrucciones, habilidades y herramientas MCP; crearás un perfil reutilizable de control de calidad (QA) y revisarás sus conclusiones respecto a la incidencia de filtrado.

## Escenario

Tailspin Toys quiere revisar de forma coherente los requisitos, la calidad del código, las comprobaciones automatizadas, la cobertura de pruebas y el comportamiento en el navegador antes de abrir una solicitud de incorporación de cambios (PR). Un agente personalizado puede coordinar el proceso y crear un informe reutilizable.

## ¿Qué es un agente personalizado?

Un agente personalizado es un perfil Markdown que define el propósito, las instrucciones y las herramientas disponibles para una versión especializada de Copilot. En este taller, crearás el perfil QA en `.github/agents/qa.agent.md` y lo seleccionarás desde Copilot CLI.

Las personalizaciones tienen funciones distintas: las instrucciones del repositorio describen los estándares del equipo; la habilidad `quality-checks` reúne comprobaciones repetibles; Playwright MCP proporciona herramientas de navegador, y el perfil QA indica a Copilot cómo utilizar esas capacidades para comprobar requisitos y comunicar hallazgos. No sustituye a esas herramientas ni requiere iniciar otra conversación.

## Crea el perfil QA

Antes de abrir la PR de la funcionalidad, pide a Copilot que cree un perfil QA reutilizable con las comprobaciones y los límites que debe respetar.

1. Vuelve a tu Codespace y confirma que la conversación de filtrado está en modo Interactive.
2. Pide al agente predeterminado que cree el perfil:

   ```plaintext
   Create a custom agent named QA in .github/agents/qa.agent.md. It should check features against their issues and agreed requirements, follow the repository instructions, run the quality-checks skill, use Playwright MCP to verify behavior, and add tests when coverage is missing.

   Have it report each requirement as pass, fail, or blocked with supporting evidence. It must ask before changing implementation code, and it must not commit changes or open pull requests.

   Just create the profile for now so I can review it.
   ```

## Inspecciona el perfil

Antes de utilizar el agente, confirma que Copilot ha incluido el flujo y los límites esperados.

1. Escribe `/diff` y abre `.github/agents/qa.agent.md`.
2. Revisa el frontmatter. `description` es obligatorio; `name` es opcional, pero proporciona un nombre claro en la interfaz.
3. Comprueba que el agente parte de los requisitos, sigue las instrucciones del repositorio, ejecuta `quality-checks` y utiliza Playwright MCP.
4. Confirma que informa de pruebas con evidencias, pide permiso antes de cambiar código de implementación y no confirma cambios ni abre PR.
5. Si falta alguna responsabilidad o límite, pide al agente predeterminado que revise el perfil.

## Ejecuta QA para la incidencia

Copilot CLI carga los agentes del proyecto al iniciar una conversación. Reanuda la conversación de filtrado para conservar la incidencia y las decisiones de planificación.

1. Selecciona QA con este comando:

   ```plaintext
   /agent QA
   ```

> [!NOTE]
> Como acabas de crear el agente, puede que no aparezca en la lista. El comando anterior lo activará.

2. Pide al agente que revise la funcionalidad:

   ```plaintext
   Review the filtering feature against the issue and the decisions in our plan. Is it ready for a PR?
   ```

3. Lee el informe cuando termine.

## Resumen y siguientes pasos

Has creado y revisado un rol especializado reutilizable, y has evaluado la funcionalidad frente a la incidencia. Ya tienes la implementación, la actualización de la habilidad, el perfil QA, las pruebas y el informe de verificación listos para revisión. A continuación, [reunirás el trabajo en una PR y utilizarás Agent Merge][next-lesson].

## Recursos

- [Crear agentes personalizados para Copilot CLI][create-agents]
- [Configuración de agentes personalizados][agent-config]

[previous-lesson]: ../6-mcp-playwright/
[next-lesson]: ../8-create-pull-request/
[create-agents]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/create-custom-agents-for-cli
[agent-config]: https://docs.github.com/copilot/reference/custom-agents-configuration
