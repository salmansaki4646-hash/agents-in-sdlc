---
title: "Lección 9 - Comandos de barra de Copilot CLI"
description: "Explora comandos de barra para gestionar el contexto, seleccionar modelos, compartir sesiones y delegar trabajo opcionalmente."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Copilot CLI incluye muchos comandos de barra para acceder a funciones avanzadas, consultar información sobre la sesión y cambiar la configuración. Ya has utilizado `/diff`, `/mcp`, `/skills`, `/agent` y `/pr`. En esta lección explorarás otros comandos útiles.

Vas a utilizar `/context` y `/compact` para revisar el contexto de la conversación, `/model` para explorar modelos, aprender cómo exportar o compartir una sesión con `/share` y explorar comandos opcionales para trabajar en paralelo, usar worktrees y delegar a cloud agent.

## Escenario

Has terminado el flujo principal de CLI. Ahora explorarás funciones adicionales para gestionar el contexto, cambiar de modelo, compartir sesiones y delegar trabajo opcionalmente en [Copilot cloud agent][about-cloud-agent].

## Explora el contexto de Copilot CLI

En tareas complejas puedes acercarte al límite de la ventana de contexto del modelo. Copilot CLI la compacta automáticamente cuando hace falta; también puedes inspeccionarla y compactarla manualmente.

1. Vuelve a tu Codespace e inicia Copilot CLI desde la raíz del repositorio si todavía no está abierto.
2. Escribe:

   ```plaintext
   /context
   ```

3. Observa el modelo, el uso de tokens y la distribución del contexto entre instrucciones del sistema, herramientas, mensajes y espacio libre.
4. Compacta la conversación:

   ```plaintext
   /compact
   ```

5. Escribe `/context` de nuevo y compara los resultados. El cambio puede ser pequeño si la conversación aún es breve.

> [!NOTE]
> Copilot CLI compacta el contexto automáticamente cuando la ventana se llena. Utiliza `/compact` para decidir cuándo hacerlo. Usa `/clear` o `/new` cuando pases a una tarea no relacionada y quieras empezar una conversación nueva.

## Elige el modelo

Cada modelo tiene diferentes puntos fuertes. Copilot CLI permite mostrar los modelos disponibles y seleccionar uno.

1. Escribe:

   ```plaintext
   /model
   ```

2. Revisa los modelos disponibles y la información de uso.
3. Mantén el modelo actual, selecciona otro o pulsa <kbd>Esc</kbd> para cerrar la lista.

## Comparte una sesión

El comando `/share` permite exportar una sesión a un archivo Markdown o HTML, crear un enlace para compartir o publicar un GitHub gist.

1. Escribe `/help` y revisa las opciones de `/share` disponibles en tu versión.
2. Si quieres compartir la sesión, elige el destino adecuado; por ejemplo, `/share file` para exportar un archivo Markdown local.
3. Revisa el contenido exportado antes de enviarlo o publicarlo. Puede incluir prompts, respuestas y detalles del proyecto.

Compartir un enlace o un gist es opcional. No publiques contenido del repositorio o de una conversación que el equipo no tenga previsto divulgar.

## Opcional: amplía el trabajo o delégalo

El flujo principal del taller ha terminado. Copilot CLI también ofrece comandos para tareas más amplias:

- `/fleet` puede dividir subtareas independientes entre subagentes y ejecutarlas en paralelo.
- `/worktree` puede crear un worktree de Git aislado para otra tarea.
- `/delegate` puede enviar una tarea a Copilot cloud agent, que trabaja de forma asíncrona y puede abrir una PR.

Estos comandos son opcionales porque pueden crear worktrees o tareas remotas adicionales. Empieza con una tarea nueva y bien delimitada, y revisa el resultado con el proceso habitual. Para profundizar en el trabajo asíncrono, consulta el [taller de cloud agent][cloud-workshop].

## Resumen y siguientes pasos

Has utilizado `/context` y `/compact` para explorar la gestión del contexto, `/model` para ver los modelos y `/share` para aprender a exportar una sesión. También has conocido comandos opcionales para el trabajo en paralelo, los worktrees y la delegación a cloud agent.

Hay más comandos de barra disponibles. Para terminar el recorrido, [repasarás lo aprendido][next-lesson] y descubrirás los siguientes pasos.

## Recursos

- [Referencia de comandos de Copilot CLI][cli-reference]
- [Gestión del contexto en Copilot CLI][context-management]
- [Acerca de Copilot cloud agent][about-cloud-agent]

[previous-lesson]: ../8-create-pull-request/
[next-lesson]: ../10-review/
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[context-management]: https://docs.github.com/copilot/concepts/agents/copilot-cli/context-management
[about-cloud-agent]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-workshop]: ../../cloud/
