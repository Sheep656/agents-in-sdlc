---
title: "Ejercicio 2 - Añadir nueva funcionalidad con el modo agente de Copilot"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

Incluso las actualizaciones más sencillas de una aplicación suelen requerir cambios en varios archivos y operaciones como ejecutar pruebas. Como persona desarrolladora, normalmente tienes que localizar los archivos necesarios, realizar cambios, ejecutar pruebas, depurar, descubrir qué archivo has olvidado, hacer otra actualización... y así sucesivamente.

Aquí es donde entra en juego el modo agente de Copilot.

El modo agente está diseñado para actuar de forma más autónoma en el IDE. Se comporta de forma parecida a una persona desarrolladora: comienza explorando la estructura existente del proyecto, realiza las actualizaciones necesarias, ejecuta tareas como pruebas y corrige automáticamente los errores detectados. Exploremos cómo utilizar el modo agente para incorporar una nueva funcionalidad al sitio.

> [!NOTE]
> Aunque los nombres sean similares, el modo agente y el agente en la nube están diseñados para experiencias distintas. El modo agente realiza el trabajo en el IDE y permite ciclos rápidos de retroalimentación e interacción. El agente en la nube actúa como compañero de programación asincrónico, trabajando como un miembro del equipo e interactuando contigo mediante incidencias y solicitudes de incorporación de cambios.

En este ejercicio aprenderás cómo:

- el modo agente de Copilot puede explorar el proyecto, identificar los archivos relevantes y realizar cambios coordinados;
- el modo agente de GitHub Copilot puede implementar nuevas funciones en la interfaz y la capa de datos;
- revisar los cambios y las pruebas generados por el modo agente antes de combinarlos en el código.

## Escenario

A medida que aumenta la lista de juegos, quieres permitir a las personas filtrar por categoría y editorial. Ya has añadido un helper de editoriales en el ejercicio anterior y ahora completarás el resto del trabajo en la capa de datos, la interfaz y las pruebas con el modo agente.

## Ejecutar el sitio web de Tailspin Toys

Antes de realizar cambios, exploremos el sitio para entender su funcionamiento actual.

El sitio web es una plataforma de financiación colectiva para juegos de mesa con temática de desarrollo. Permite listar juegos y mostrar detalles sobre ellos. Es una única aplicación Astro que genera páginas como HTML estático durante la compilación. Las páginas consultan directamente una base de datos SQLite local en el frontmatter mediante Drizzle ORM; no existe una API de backend independiente ni un framework de interfaz cliente. Los helpers reutilizables de acceso a datos viven en `src/lib/` y la interactividad se añade mediante un pequeño script Astro `<script>` con API DOM estándar.

### Iniciar el sitio web

Se ha proporcionado una tarea `npm run dev` que inicia el servidor de desarrollo único de Astro:

1. Vuelve al codespace. Deberías haber vuelto a `main` después del ejercicio anterior.
2. Abre una terminal nueva pulsando <kbd>Control</kbd>+<kbd>\`</kbd> (Mac) o <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux).
3. Crea y cambia a una rama nueva para el trabajo de filtrado:

   ```bash
   git checkout main
   git pull
   git checkout -b filtering-vscode
   ```

4. Ejecuta:

   ```bash
   npm run dev
   ```

   Cuando el servidor esté listo, verás un banner con la URL, similar a:

   ```bash
   🚀 Tailspin Toys is ready!
      Astro server: http://localhost:4321
      Press Ctrl-C to stop.
   ```

> [!NOTE]
> Si aparece un cuadro de diálogo para abrir `http://localhost:4321`, ciérralo seleccionando la **x**.

5. Mantén pulsadas <kbd>Command</kbd> (Mac) o <kbd>Ctrl</kbd> (Windows/Linux) y selecciona la dirección `http://localhost:4321` en el terminal.

> [!NOTE]
> En un codespace, al seleccionar la URL de localhost desde el terminal se abrirá automáticamente `https://<nombre-del-codespace>-4321.app.github.dev/`, un túnel privado hacia el servidor de tu codespace.

### Explorar el sitio web

Cuando el sitio esté en ejecución, puedes explorar sus funciones principales:

- **Home Page**: muestra una lista de juegos de mesa con título, imagen y descripción.
- **Game Details Page**: al seleccionar un juego, se muestra una página de detalles con título, descripción, editorial y categoría.

## Explorar el backlog con Copilot

> [!TIP]
> **Abrir Copilot Chat**
>
> Antes de comenzar los ejercicios siguientes, vuelve al codespace, abre el panel de Copilot Chat y selecciona **New Chat**.

La implementación inicial es funcional, pero queremos ampliarla con nuevas capacidades. Vamos a revisar el backlog. Cuando creaste el proyecto a partir de la plantilla, se generaron automáticamente varias incidencias.

1. Selecciona **Agent** en el selector de agentes de la vista Chat. El agente planifica e implementa cambios en varios archivos, ejecuta comandos y utiliza herramientas.

   ![Captura del selector de agentes en la vista Chat](../../../_images/shared-chat-mode-selector.png)

2. Selecciona **Claude Sonnet 4.5** entre los modelos disponibles.

> [!CAUTION]
> Los autores no indican una preferencia por un modelo concreto. Claude Sonnet 4.5 se utilizó al crear el taller y por eso aparece en las instrucciones. Los resultados pueden variar porque los modelos de lenguaje son probabilísticos.

> [!NOTE]
> Debido a la naturaleza probabilística de los modelos, Copilot puede utilizar un comando MCP distinto, pero debería completar la tarea.

3. Pide a Copilot que muestre el backlog:

   ```plaintext
   Please show me the backlog of items from my GitHub repository. Help me prioritize them based on those which will be most useful to the user.
   ```

4. Selecciona **Continue** para listar las incidencias.
5. Revisa la lista generada.

Copilot también puede priorizar los elementos según los que considera más útiles para la persona usuaria.

## Revisar los archivos de instrucciones

Antes de iniciar al agente para generar código, conviene revisar el archivo de instrucciones que proporcionará contexto a Copilot. Utilizarás el archivo de [interfaz de usuario (UI)][ui-instructions], que explica cómo añadir funcionalidad al sitio.

1. En el codespace, ve a `.github/instructions/ui.instructions.md`.
2. Observa las directrices generales:
   - visión general de la arquitectura;
   - principios de diseño de componentes, comprobabilidad y accesibilidad;
   - enlaces a instrucciones específicas de Astro, Tailwind CSS y Drizzle.

> [!TIP]
> Los archivos de instrucciones permiten hacer referencia a otros archivos de instrucciones y a archivos del proyecto. Las rutas son relativas al archivo de instrucciones.

## Implementar la funcionalidad de filtrado

Completar el filtrado requiere al menos tres cambios:

- añadir o perfeccionar la lógica de filtrado en la capa de datos (`src/lib/`);
- añadir o actualizar pruebas del comportamiento de filtrado;
- actualizar la página de listado de juegos para incorporar la interfaz.

Las pruebas deben ejecutarse y finalizar correctamente antes de combinar los cambios.

1. Continúa en la conversación actual o inicia una nueva seleccionando **New Chat**.
2. Selecciona **Add Context**, **Instructions** y el archivo **ui**.

   ![Captura del selector de instrucciones de UI](../../../_images/ex3-select-instructions-file.png)

3. Mantén seleccionado **Agent**.
4. Mantén seleccionado **Claude Sonnet 4.5**.
5. Pide a Copilot implementar la funcionalidad basándose en la incidencia relacionada:

   ```plaintext
   Please update the site to include filtering by publisher and category based on the requirements from the related GitHub issue in the backlog. A publishers helper already exists from the previous exercise, so preserve and refine that work as needed while completing the remaining data-layer, UI, and tests. Ensure all tests are passing before completion. The server is already running, so you do not need to start it up.
   ```

6. Observa cómo Copilot comienza explorando el proyecto y localizando los helpers de datos, la interfaz y las pruebas. Después modifica los archivos y ejecuta las pruebas.

   ![Captura de Copilot explorando los archivos del proyecto](../../../_images/ex3-agent-mode-explores.png)

> [!NOTE]
> Copilot puede explorar el proyecto, modificar archivos y ejecutar pruebas durante varios minutos. Puede aparecer un diálogo con los botones **Keep** y **Undo**. Al terminar, podrás aceptar o deshacer todos los cambios.

7. Cuando se solicite, selecciona **Continue** para ejecutar las pruebas.

   ![Captura del diálogo de Copilot Chat para confirmar la ejecución de pruebas](../../../_images/ex3-agent-mode-run-tests.png)

8. Pueden producirse pausas o fallos temporales de pruebas. Copilot alternará entre generar código y ejecutar pruebas hasta completar la tarea sin errores.

   ![Captura de una sesión completa de Copilot Agent Mode](../../../_images/ex3-agent-mode-proposed-changes.png)

9. Revisa el código generado.

> [!CAUTION]
> Siempre es importante revisar el código generado por Copilot o cualquier herramienta de IA.

10. Vuelve al navegador y prueba la nueva funcionalidad.
11. Cuando hayas confirmado que todo funciona y revisado el código, selecciona **Keep** en Copilot Chat.

## Resumen y pasos siguientes

¡Enhorabuena! Has aprendido a utilizar el modo agente de GitHub Copilot para añadir capacidades al sitio de Tailspin Toys:

- el modo agente puede implementar nuevas funciones en la interfaz y la capa de datos;
- puede explorar el proyecto, localizar los archivos relevantes y realizar cambios coordinados;
- debes revisar los cambios y las pruebas antes de incorporarlos al código.

Ahora [probaremos la funcionalidad con el servidor MCP de Playwright][next-lesson] y abriremos una solicitud de incorporación de cambios.

### Exploración opcional: implementar paginación

Cuando crezca la lista de juegos, será necesario habilitar la paginación. Utiliza las habilidades aprendidas en este ejercicio y pide a Copilot que implemente la paginación. Ten en cuenta:

- seguir las buenas prácticas existentes y los archivos de instrucciones;
- decidir si la persona usuaria puede seleccionar el tamaño de página o si será fijo;
- proporcionar a Copilot orientación clara en el prompt;
- iterar con Copilot si hace falta; es el flujo normal al trabajar con él.

## Recursos

- [Modos ask, edit y agent de Copilot: qué hacen y cuándo utilizarlos][choose-mode]
- [Modo agente en VS Code][vs-code-agent-mode]

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
[choose-mode]: https://github.blog/ai-and-ml/github-copilot/copilot-ask-edit-and-agent-modes-what-they-do-and-when-to-use-them/
[vs-code-agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
