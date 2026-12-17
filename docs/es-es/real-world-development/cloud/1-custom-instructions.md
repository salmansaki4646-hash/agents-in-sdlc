---
title: "Ejercicio 1 - Instrucciones personalizadas (agente en la nube)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← Lección anterior: Requisitos previos][previous-lesson] · [Siguiente lección: Agente de GitHub Copilot en la nube →][next-lesson]

El contexto es clave cuando se trabaja con IA generativa. Los [archivos de instrucciones][instruction-files] proporcionan contexto y directrices para que Copilot entienda no solo qué quieres, sino también cómo debe hacerlo.

En este ejercicio:

- explorarás cómo el contexto específico del proyecto, las directrices de programación y los estándares de documentación llegan a Copilot mediante las instrucciones personalizadas del repositorio y los archivos de instrucciones limitados a determinadas rutas;
- añadirás un nuevo estándar para todo el repositorio en `.github/copilot-instructions.md`.

> [!NOTE]
> A diferencia de los recorridos de VS Code y CLI, aquí no ejecutarás una comparación de prompts antes y después: el agente de GitHub Copilot en la nube trabaja de forma asíncrona en incidencias de GitHub, por lo que el efecto es más difícil de demostrar lado a lado en tiempo real. Verás la influencia del archivo de instrucciones más adelante en este recorrido, cuando revises las solicitudes de incorporación de cambios que genere el agente en la nube.

## Archivos de instrucciones

### Escenario

Tailspin Toys tiene varias pautas de desarrollo:

- la capa de datos siempre necesita pruebas unitarias;
- la interfaz debe utilizar un tema oscuro moderno;
- el código debe incluir comentarios de documentación TSDoc;
- cada archivo debe empezar con un bloque de comentarios que explique su propósito.

Los archivos de instrucciones ayudarán a Copilot a realizar las tareas de acuerdo con estas prácticas.

### Instrucciones personalizadas

Las instrucciones personalizadas permiten proporcionar contexto y preferencias a Copilot, de modo que pueda comprender mejor tu estilo de programación y tus requisitos. Esta función puede ayudarte a orientar a Copilot para obtener sugerencias y fragmentos de código más relevantes. Puedes especificar las convenciones de programación, las bibliotecas e incluso los tipos de comentarios que prefieres incluir en el código. Puedes crear instrucciones para todo el repositorio o para tipos de archivo concretos que aporten contexto a una tarea.

Hay dos tipos de archivos de instrucciones:

- `.github/copilot-instructions.md`, un único archivo de instrucciones que se envía a Copilot en **cada** solicitud realizada para el repositorio. Debe contener información a nivel de proyecto, es decir, contexto relevante para la mayoría de las solicitudes enviadas a Copilot desde Chat o la CLI. Puede incluir la pila tecnológica utilizada, una descripción general de lo que se está creando, las buenas prácticas y otras directrices globales.
- Los archivos `.github/instructions/*.instructions.md` permiten crear instrucciones para tareas o tipos de archivo concretos. Puedes utilizarlos para proporcionar directrices sobre lenguajes específicos, como TypeScript o Astro, o sobre tareas como crear un componente de interfaz o un nuevo conjunto de pruebas unitarias.

> [!NOTE]
> Cuando trabajas en tu IDE, los archivos de instrucciones solo se usan para generar código en Copilot Chat, no para completar código ni sugerir la siguiente edición.
>
> Copilot Chat, Copilot CLI y el agente de GitHub Copilot en la nube utilizan tanto las instrucciones a nivel de repositorio como los archivos `*.instructions.md` con frontmatter `applyTo` al generar código.
>
> Por último, Copilot admite [archivos de instrucciones que siguen otros estándares][custom-instructions-support], incluidos los archivos AGENTS.md y CLAUDE.md.

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

### Buenas prácticas para gestionar archivos de instrucciones

Una explicación completa sobre cómo crear archivos de instrucciones queda fuera del alcance de este taller. Sin embargo, los ejemplos incluidos en el proyecto representan un enfoque válido. En general:

- Mantén las instrucciones de `copilot-instructions.md` centradas en la orientación a nivel de proyecto, como la descripción de lo que se está creando, la estructura del proyecto y los estándares globales de programación.
- Usa los archivos `*.instructions.md` para proporcionar instrucciones específicas según el tipo de archivo (pruebas unitarias, componentes de Astro, capa de datos) o según la tarea.
- Utiliza lenguaje natural. Mantén las indicaciones claras y proporciona ejemplos de cómo debe o no debe ser el código.

No existe una única forma de crear archivos de instrucciones, igual que no existe una única forma de utilizar la IA. Mediante pruebas y experimentación descubrirás qué funciona mejor para tu proyecto.

> [!TIP]
> Cada proyecto que utilice GitHub Copilot debería contar con una colección sólida de archivos de instrucciones. Al explorar los archivos de este proyecto, verás que existen instrucciones para numerosos tipos de tarea, como [actualizaciones de interfaz][ui-instructions] y [Astro][astro-instructions].
>
> Copilot también puede ayudarte a generar archivos de instrucciones. Cada superficie ofrece una forma distinta de hacerlo. Por ejemplo, **Configure Chat → Generate Agent Instructions** en VS Code o `/init` en Copilot CLI. Este recorrido señalará el procedimiento adecuado cuando corresponda.
>
> ¿Buscas plantillas o un punto de partida? Explora [awesome-copilot][awesome-copilot], un repositorio lleno de archivos de instrucciones, agentes personalizados y otros recursos.

## Explora los archivos de instrucciones de este proyecto

1. Abre `.github/copilot-instructions.md` y revisa la descripción del proyecto, **Agent notes**, **Code standards**, **Scripts** y **Repository Structure**. En **Code standards**, observa las directrices anidadas para **GitHub Actions Workflows**.
2. Explora `.github/instructions`; contiene instrucciones para Astro, Drizzle, pruebas y otras tareas.
3. Abre `.github/instructions/unit-tests.instructions.md` y observa el campo `applyTo`, que define el glob relativo a la raíz del repositorio. Por ejemplo, coincide con archivos de prueba TypeScript como `**/*.test.ts`.
4. Revisa las instrucciones de pruebas unitarias.
5. Abre `.github/instructions/drizzle.instructions.md` y desplázate hasta el final. Sus enlaces a otras instrucciones y a archivos de ejemplo permiten dividir conjuntos de directrices en archivos más pequeños y reutilizables. Las rutas son relativas al archivo de instrucciones.

> [!NOTE]
> **Code formatting requirements** describe los estándares del proyecto, pero todavía no exige documentación dentro del código. Añadirás reglas para comentarios TSDoc y encabezados de archivo.

## Añade un estándar del repositorio

El siguiente es el único paso de edición que realizarás aquí: añade una regla para todo el proyecto que indique que la documentación debe incluir comentarios de documentación TSDoc y un encabezado de comentario a nivel de archivo. El agente en la nube tendrá en cuenta esta regla cuando trabaje en las incidencias que le asignes más adelante en este recorrido.

Antes de editar, crea una rama de trabajo (el agente en la nube leerá las instrucciones desde la rama a la que se dirija la incidencia, pero de todos modos confirmaremos las modificaciones de forma limpia):

1. En el terminal del codespace, crea una rama:

   ```bash
   git checkout -b custom-instructions-cloud
   ```

Como hemos señalado antes, `.github/copilot-instructions.md` está diseñado para proporcionar información a nivel de proyecto a Copilot. Vamos a asegurarnos de que los estándares de programación del repositorio estén documentados para mejorar las sugerencias de código.

1. Vuelve a abrir `.github/copilot-instructions.md`.
2. Localiza la sección **Code formatting requirements**, cerca de la línea 27. Observa cómo documenta los estándares de programación del proyecto, pero todavía no contiene ninguna regla sobre documentación dentro del código, razón por la que el helper generado no incluía comentarios de documentación.
3. Añade las siguientes líneas Markdown justo después de los estándares existentes para indicar a Copilot que debe añadir encabezados de comentario a los archivos y comentarios de documentación TSDoc:

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. Guarda el archivo.

> [!TIP]
> Como viste en la lección anterior, los archivos de instrucciones pueden crearse a nivel de repositorio (`.github/copilot-instructions.md`) para aportar orientación global o como archivos `*.instructions.md` para lenguajes, tipos de archivo o tareas concretas. El archivo a nivel de repositorio es el lugar adecuado para estándares globales del proyecto, como la regla de comentarios de documentación que acabas de añadir.

## Confirma, envía y combina la actualización de las instrucciones

El agente en la nube lee los archivos de instrucciones de la rama a la que se asigna la incidencia. Cuando asignes una incidencia a Copilot en el siguiente ejercicio, Copilot ramificará desde `main`; por tanto, los cambios de las instrucciones deben llegar a `main` para que el agente pueda utilizarlos.

## Confirma, envía y combina la actualización

1. Prepara y confirma el cambio:

   ```bash
   git add .github/copilot-instructions.md
   git commit -m "Add doc comment and file-header standards to copilot instructions"
   ```

2. Envía la rama:

   ```bash
   git push -u origin custom-instructions-cloud
   ```

3. En github.com, abre una solicitud de incorporación de cambios de `custom-instructions-cloud` a `main` y combínala. Si prefieres trabajar directamente en `main`, puedes omitir la rama y confirmar el cambio allí.

> [!TIP]
> Si prefieres trabajar directamente en `main` durante este taller, puedes omitir la rama y confirmar los cambios directamente en `main`. El paso de crear una rama se incluye para que el taller refleje la forma de trabajar en un proyecto real.

## Resumen y siguientes pasos

Has explorado cómo Copilot utiliza los archivos de instrucciones y añadido un estándar general a `.github/copilot-instructions.md`. Verás cómo influye en el trabajo de cloud agent durante el resto del recorrido. A continuación, [asignarás tu primera incidencia al agente en la nube][next-lesson].

## Recursos

- [Archivos de instrucciones para personalizar GitHub Copilot][instruction-files]
- [Buenas prácticas para las instrucciones personalizadas][instructions-best-practices]
- [Consejos para escribir mejores instrucciones personalizadas][copilot-instructions-five-tips]
- [Awesome Copilot][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-cloud-agent/
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
