---
title: "Ejercicio 1 - Instrucciones personalizadas (VS Code)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← Lección anterior: Requisitos previos][previous-lesson] · [Siguiente lección: Modo de agente →][next-lesson]

El contexto es clave cuando se trabaja con IA generativa. Los [archivos de instrucciones][instruction-files] permiten proporcionar contexto sobre cómo generar código y ayudan a Copilot a entender no solo qué código quieres, sino también cómo debe estructurarse.

En este ejercicio vas a:

- explorar cómo las instrucciones personalizadas del repositorio y las instrucciones específicas de rutas proporcionan contexto, directrices de programación y estándares de documentación;
- generar el primer bloque de datos para el filtrado (un helper de editoriales) con las instrucciones actuales;
- añadir un estándar general a `.github/copilot-instructions.md`;
- repetir el mismo prompt y observar cómo el código adopta el nuevo estándar;
- confirmar las instrucciones y el helper en `main` para que Copilot pueda utilizar la guía actualizada en el siguiente ejercicio.

> [!CAUTION]
> El código generado puede no seguir todos los estándares que indiques. Copilot no es determinista. El objetivo es observar la tendencia después de actualizar las instrucciones, no obtener una salida idéntica carácter por carácter.

## Archivos de instrucciones

### Escenario

Como corresponde a una buena empresa de desarrollo, Tailspin Toys cuenta con pautas y requisitos para sus prácticas de desarrollo, entre ellos:

- la capa de datos siempre necesita pruebas unitarias;
- la interfaz debe utilizar un tema oscuro y una apariencia moderna;
- la documentación debe añadirse al código en forma de comentarios de documentación TSDoc;
- cada archivo debe comenzar con un bloque de comentarios que describa su propósito.

A través de los archivos de instrucciones te asegurarás de que Copilot dispone de la información adecuada para realizar las tareas conforme a estas prácticas.

### Instrucciones personalizadas

Las instrucciones personalizadas permiten proporcionar contexto y preferencias a Copilot, para que comprenda mejor tu estilo de programación y tus requisitos. Puedes especificar convenciones de código, bibliotecas y los tipos de comentarios que prefieres. Puedes crear instrucciones para todo el repositorio o para tipos de archivo concretos.

Hay dos tipos de archivos de instrucciones:

- `.github/copilot-instructions.md`, que se envía a Copilot en todas las solicitudes realizadas para el repositorio. Contiene información a nivel de proyecto, como la pila tecnológica, una descripción de lo que se está creando, las buenas prácticas y la orientación global.
- `.github/instructions/*.instructions.md`, que puede proporcionar directrices para lenguajes como TypeScript o Astro o para tareas como crear componentes de interfaz o pruebas.

> [!NOTE]
> En el IDE, los archivos de instrucciones solo se utilizan para generar código en Copilot Chat, no para completar código ni sugerir la siguiente edición.
>
> Copilot Chat, Copilot CLI y el agente en la nube utilizan tanto las instrucciones del repositorio como los archivos `*.instructions.md` con frontmatter `applyTo`.
>
> Copilot también admite instrucciones que siguen otros estándares, incluidos AGENTS.md y CLAUDE.md.

### Buenas prácticas para gestionar archivos de instrucciones

- Mantén `copilot-instructions.md` centrado en la orientación a nivel de proyecto: descripción del producto, estructura del proyecto y estándares globales de programación.
- Utiliza `*.instructions.md` para tipos de archivo concretos (pruebas unitarias, componentes de Astro, capa de datos) o tareas concretas.
- Escribe en lenguaje natural y proporciona ejemplos claros de cómo debe o no debe ser el código.

No existe una única forma de crear archivos de instrucciones ni de utilizar la IA. Mediante pruebas descubrirás qué funciona mejor en tu proyecto.

> [!TIP]
> Cada proyecto que utilice GitHub Copilot debería contar con una colección sólida de archivos de instrucciones. En este proyecto encontrarás archivos para [actualizaciones de interfaz][ui-instructions] y [Astro][astro-instructions].
>
> Copilot también puede ayudarte a generar archivos de instrucciones. Por ejemplo, puedes utilizar **Configure Chat → Generate Agent Instructions** en VS Code o `/init` en Copilot CLI.
>
> Si buscas plantillas, explora [awesome-copilot][awesome-copilot], un repositorio lleno de instrucciones, agentes personalizados y otros recursos.

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support
[instruction-files]: https://code.visualstudio.com/docs/copilot/copilot-customization

## Explora las instrucciones del proyecto

Dedica un momento a leer los archivos de instrucciones incluidos en el repositorio: hay un archivo principal `copilot-instructions.md` y una colección de archivos `*.instructions.md` para distintas tareas. Ábrelos en el editor o en la interfaz web de GitHub.

1. Abre `.github/copilot-instructions.md`.
2. Explora el archivo y observa la breve descripción del proyecto, así como secciones como **Agent notes**, **Code standards**, **Scripts** y **Repository Structure**. Dentro de **Code standards**, fíjate en la orientación anidada sobre **GitHub Actions Workflows**. Estas pautas se aplican a todas las interacciones con Copilot.
3. Abre la carpeta `.github/instructions` y revisa su contenido. Encontrarás instrucciones para archivos Astro, la capa de datos Drizzle, pruebas y más.
4. Abre `.github/instructions/unit-tests.instructions.md`. Observa el campo `applyTo` situado al principio: establece un glob relativo a la raíz del repositorio que determina a qué archivos se aplican las instrucciones. Aquí coincidirá con cualquier archivo de prueba TypeScript, por ejemplo `**/*.test.ts`.
5. Revisa las instrucciones específicas para crear pruebas unitarias del proyecto.
6. Por último, abre `.github/instructions/drizzle.instructions.md` y desplázate al final. Observa los enlaces a otros archivos de instrucciones, como `unit-tests.instructions.md`, y a archivos existentes del proyecto. Así puedes dividir conjuntos de instrucciones grandes en archivos reutilizables más pequeños y señalar a Copilot ejemplos que seguir al generar código. Las rutas son relativas al archivo de instrucciones, no a la raíz del repositorio.

> [!NOTE]
> La sección **Code formatting requirements** aún no exige documentación dentro del código. Añadirás reglas para comentarios TSDoc y encabezados de archivo.

## Crea una rama para los cambios

1. Vuelve al codespace, abre un terminal y crea una rama:

   ```bash
   git checkout -b custom-instructions
   ```

## Usa Copilot Chat antes de actualizar las instrucciones

> [!TIP]
> **Abre Copilot Chat**
>
> Antes de comenzar los ejercicios siguientes, vuelve al codespace, abre el panel de Copilot Chat y selecciona **New Chat** para iniciar una conversación limpia. El modo y la selección del modelo pueden variar según el ejercicio: cada paso indicará cuál utilizar.

Para ver el efecto de las instrucciones personalizadas, empieza enviando un prompt con los archivos de instrucciones actuales. Después, los actualizarás y volverás a enviar el mismo prompt para observar la diferencia.

1. Cierra las pestañas del editor abiertas de ejercicios anteriores para que Copilot utilice solo el contexto que deseas.
2. Abre `src/lib/publishers.ts` para que Copilot sepa dónde debe ubicarse el helper.
3. Selecciona **Agent** en el menú desplegable de agentes de la vista Chat.

   ![Captura del selector de modo en la vista Chat](../../../_images/shared-chat-mode-selector.png)

4. Envía el siguiente prompt:

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

5. Copilot explorará el proyecto y aplicará cambios, posiblemente en el helper y sus pruebas.
6. Observa que el helper propuesto es una función tipada que recibe un cliente `db` como primer argumento y devuelve una matriz tipada de editoriales. Esto procede de las convenciones de la capa de datos definidas en `.github/instructions/drizzle.instructions.md`, que se aplica a `src/lib/*.ts`.
7. Comprueba que al código propuesto le faltan comentarios de documentación TSDoc y un encabezado de archivo.

> [!CAUTION]
> Como Copilot es probabilístico, quizá añada comentarios aunque no se lo pidas. En ese caso, céntrate en la mejora de consistencia tras actualizar las instrucciones.

## Añade un estándar del repositorio

1. Abre `.github/copilot-instructions.md` y localiza **Code formatting requirements**.
2. Añade estas líneas de Markdown debajo de los estándares existentes:

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

3. Guarda el archivo.

El archivo de instrucciones del repositorio es el lugar adecuado para estándares globales, como los comentarios de documentación.

## Repite el prompt y observa el cambio

1. Vuelve a Copilot Chat y selecciona **New Chat** para limpiar la conversación.
2. Vuelve a abrir `src/lib/publishers.ts` para que Copilot se centre en el archivo correcto.
3. Envía el **mismo prompt** que antes:

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

4. Observa que el archivo propuesto empieza ahora con un bloque de comentarios similar a:

   ```typescript
   /**
    * Helpers de acceso a datos de editoriales para la plataforma de financiación colectiva Tailspin Toys.
    * Proporciona funciones para recuperar información de editoriales desde la base de datos.
    */
   ```

5. Observa que la función propuesta ahora incluye un comentario TSDoc similar a:

   ```typescript
   /**
    * Devuelve una lista de todas las editoriales con su identificador y nombre.
    *
    * @param db - El cliente de base de datos Drizzle.
    * @returns Una promesa que se resuelve en una matriz de objetos de editorial.
    */
   ```

Acabas de orientar a Copilot para que siga un nuevo estándar del proyecto y lo aplique a código real que utilizará el siguiente ejercicio.

## Confirma las instrucciones y envía la rama

Las instrucciones son activos del repositorio y se gestionan igual que cualquier otro elemento. Confirma y envía la rama.

1. Abre una nueva ventana de terminal con <kbd>Control</kbd>+<kbd>`</kbd> (Mac) o <kbd>Ctrl</kbd>+<kbd>`</kbd> (Windows/Linux).
2. Comprueba que están presentes las instrucciones y los cambios del helper:

   ```bash
   git status
   ```

3. Prepara y confirma la actualización de las instrucciones y todos los archivos modificados por Copilot:

   ```bash
   git add .github/copilot-instructions.md src/lib/publishers.ts
   # Si git status muestra otros archivos compatibles, por ejemplo pruebas, añádelos también.
   git commit -m "Add doc comment standards and publishers helper foundation"
   ```

4. Envía la rama:

   ```bash
   git push -u origin custom-instructions
   ```

## Crea y combina una solicitud de incorporación de cambios

Con la rama enviada, crea una solicitud de incorporación de cambios y relaciónala con la incidencia del estándar de documentación. Puedes hacerlo manualmente, pero Copilot puede hacerlo por ti mediante las herramientas de GitHub conectadas al proyecto.

> [!NOTE]
> Este es el primer ejercicio en el que Copilot actuará en GitHub por ti. La plantilla del proyecto ya integra las herramientas de GitHub en el entorno, así que no tienes que configurarlas. La primera vez que Copilot utilice una, es posible que VS Code te pida iniciar sesión en GitHub. Sigue las instrucciones y permite la acción.

1. Abre Copilot Chat dentro del codespace.
2. Pulsa <kbd>Control</kbd>+<kbd>Command</kbd>+<kbd>I</kbd> (Mac) o <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>I</kbd> (Windows/Linux) para abrir la vista Chat y asegúrate de que esté seleccionado **Agent**.
3. Pide a Copilot que encuentre la incidencia relacionada con las instrucciones, cree una PR desde la rama actual y describa tanto las instrucciones como la base del helper de editoriales:

   ```text
   Find the issue related to updating the instructions file. Create a new PR from the current branch, highlight that the PR closes that issue, and include that we also added the publishers helper foundation for the upcoming filtering work.
   ```

4. Copilot buscará la incidencia y creará la PR.
5. Cuando se solicite **Allow** para que Copilot realice acciones en GitHub en tu nombre, revisa la acción y selecciona **Allow** si corresponde.
6. Cuando se haya creado la PR, pide a Copilot que la combine en `main` y que vuelva a esa rama localmente:

   ```text
   Merge the PR into main. Then return to main locally, and pull the latest code so we are up to date.
   ```

7. Cuando se solicite **Allow** para las acciones de GitHub y los comandos de shell, revisa cada acción y selecciónala si corresponde.

Ya has creado y combinado una solicitud de incorporación de cambios con ayuda de GitHub Copilot.

## Resumen y siguientes pasos

Has explorado cómo Copilot utiliza el contexto de los archivos de instrucciones y has usado Copilot Chat en VS Code para:

- enviar un prompt de generación de código y observar el resultado con las instrucciones existentes;
- añadir un nuevo estándar general a `.github/copilot-instructions.md`;
- repetir el mismo prompt y comprobar que el código propuesto adopta el nuevo estándar;
- confirmar la actualización de las instrucciones y la base del helper en `main`, para que el siguiente ejercicio pueda continuar desde ellas.

A continuación, pondrás esas instrucciones a trabajar en el [modo de agente][next-lesson] mientras Copilot añade una nueva función al código.

## Recursos

- [Archivos de instrucciones para personalizar GitHub Copilot][instruction-files]
- [Buenas prácticas para las instrucciones personalizadas][instructions-best-practices]
- [Consejos para escribir mejores instrucciones personalizadas][copilot-instructions-five-tips]
- [Instrucciones personales para GitHub Copilot][personal-instructions]
- [Awesome Copilot][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-agent-mode/
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[personal-instructions]: https://docs.github.com/copilot/customizing-copilot/adding-personal-custom-instructions-for-github-copilot
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
