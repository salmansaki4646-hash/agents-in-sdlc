---
title: "Ejercicio 5 - Supervisar y gestionar agentes"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← Lección anterior: Agentes personalizados][previous-lesson] · [Siguiente lección: Iterar sobre el trabajo de Copilot →][next-lesson]

En el modo de agente, GitHub Copilot explora el código, propone cambios, edita archivos y ejecuta comandos. Copilot Chat en VS Code muestra las llamadas a herramientas y las ediciones en tiempo real. Puedes revisar cada diff, aceptar o rechazar los cambios y orientar la conversación con prompts de seguimiento.

En este ejercicio supervisarás el trabajo del agente de accesibilidad, revisarás sus cambios y lo dirigirás durante la sesión para que añada un selector de tema claro además del modo de alto contraste.

En este ejercicio:

- supervisarás el trabajo del agente de accesibilidad en tiempo real;
- revisarás y aceptarás las ediciones propuestas;
- dirigirás al agente durante la sesión para añadir un control de modo claro junto al modo de alto contraste.

## Escenario

El agente personalizado de accesibilidad de la [Lección 4][previous-lesson] está implementando el modo de alto contraste. Mientras el trabajo está en curso, el equipo de diseño ha solicitado una nueva función: también quiere un control de modo claro para las personas que encuentran demasiado oscuro el tema predeterminado. En lugar de empezar una conversación nueva, dirigirás la sesión existente para ampliar el trabajo.

## Supervisa el progreso de Copilot

La vista de Copilot Chat muestra los archivos que explora, los comandos que ejecuta y las ediciones que propone. Cada cambio aparece con una diferencia y los controles **Keep** y **Undo**.

1. Vuelve a la vista de Copilot Chat de la lección anterior.
2. Mientras el agente trabaja, desplázate por el chat para observar cada llamada a herramientas: lecturas de archivos, ediciones y comandos de terminal.
3. Cuando el agente propone una edición, aparece una diferencia en línea:
   - selecciona **Keep** para aceptar el cambio;
   - selecciona **Undo** para revertir el cambio y permitir otro intento.
4. También puedes abrir el indicador **Files changed** en la parte superior del chat para ver todos los archivos modificados durante la sesión.
5. Espera a que termine el modo de alto contraste. Si una herramienta solicita permiso, por ejemplo para ejecutar un comando, revisa la acción y selecciona **Allow** solo si estás de acuerdo.

## Pide al agente que añada un modo claro

Como continúas en la misma conversación, el agente conserva el contexto de los componentes, los estilos y el patrón de almacenamiento local utilizados para el modo de alto contraste.

1. Envía este prompt de seguimiento en Copilot Chat:

   ```plaintext
   Nice work! Now add a light-mode toggle alongside the high-contrast toggle. Light mode should follow the same pattern — persist via local storage and be accessible from the same area of the UI. The user should be able to enable high-contrast and light mode independently.
   ```

2. Revisa cada cambio nuevo y selecciona **Keep** o **Undo**.
3. Si el agente toma una dirección que no quieres, puedes detenerlo con **Stop** y enviar una aclaración.

> [!TIP]
> Dirigir una sesión en curso es más rápido que empezar de nuevo. Puedes pedir ajustes («simplifica el CSS y utiliza variables CSS»), corregir el enfoque («no añadas un tercer control; integra el modo claro en el panel de configuración existente») o ampliar el alcance («añade también atajos de teclado para ambos controles»).

## Revisa los cambios

1. Abre la vista **Source Control** de VS Code y revisa la lista completa de archivos.
2. Abre algunos archivos y comprueba que los cambios siguen las prácticas de accesibilidad del agente: atributos ARIA, navegación por teclado, HTML semántico y persistencia mediante almacenamiento local.
3. Cuando estés conforme, prepara y confirma los cambios en Source Control. Publicarás la rama en la siguiente lección.

## Resumen y siguientes pasos

Has supervisado y dirigido una sesión de Copilot Chat: has revisado las ediciones, aceptado o rechazado cambios y utilizado un prompt de seguimiento para ampliar el trabajo sin perder contexto.

En esta lección has explorado:

- cómo supervisar el trabajo de un agente en tiempo real;
- cómo aceptar o rechazar ediciones individuales;
- cómo dirigir una sesión en curso con prompts de seguimiento.

En la [siguiente lección][next-lesson] publicarás el trabajo de accesibilidad en una solicitud de incorporación de cambios y revisarás los cambios que haya producido el agente.

## Recursos

- [Copilot Chat en VS Code][copilot-chat-vscode]
- [Uso del modo de agente][agent-mode]

[previous-lesson]: ../4-custom-agents/
[next-lesson]: ../6-iterating/
[copilot-chat-vscode]: https://code.visualstudio.com/docs/copilot/chat/copilot-chat
[agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
