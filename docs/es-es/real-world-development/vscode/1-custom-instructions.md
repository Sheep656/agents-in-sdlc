---
title: "Ejercicio 1 - Instrucciones personalizadas (VS Code)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← Lección anterior: Requisitos previos][previous-lesson] · [Siguiente lección: Modo agente →][next-lesson]

El contexto es clave al trabajar con IA generativa. Si una tarea debe realizarse de una forma concreta —o hay información de fondo que Copilot debería conocer— debes asegurarte de que ese contexto esté disponible. Existen varias formas de compartir contexto específico con Copilot. Una de las principales son los [archivos de instrucciones][instruction-files], que permiten proporcionar orientaciones sobre la generación de código.

En este ejercicio:

- explorarás cómo el contexto específico del proyecto, las directrices de codificación y los estándares de documentación llegan a Copilot mediante instrucciones personalizadas del repositorio y archivos de instrucciones con ámbito de ruta;
- generarás el primer bloque de datos para el filtrado (un helper de editoriales) con las instrucciones actuales;
- añadirás un nuevo estándar global del repositorio en `.github/copilot-instructions.md`;
- ejecutarás de nuevo el mismo prompt y observarás cómo el código generado adopta el nuevo estándar;
- confirmarás la actualización de instrucciones y el bloque de filtrado en `main` para que Copilot pueda utilizar la nueva directriz en el siguiente ejercicio.

> [!CAUTION]
> El código generado puede desviarse de algunos estándares establecidos. Copilot no es determinista. El objetivo de este ejercicio es observar la tendencia del cambio de comportamiento después de actualizar las instrucciones, no obtener una coincidencia carácter por carácter.

## Archivos de instrucciones

### Escenario

Como cualquier equipo de desarrollo responsable, Tailspin Toys tiene un conjunto de directrices y requisitos para sus prácticas de desarrollo:

- La capa de datos siempre necesita pruebas unitarias.
- La interfaz debe usar el modo oscuro y tener un aspecto moderno.
- Debe añadirse documentación al código en forma de comentarios TSDoc.
- Al principio de cada archivo debe añadirse un bloque de comentarios que describa su propósito.

Gracias a los archivos de instrucciones, garantizarás que Copilot disponga de la información correcta para realizar las tareas conforme a las prácticas indicadas.

### Instrucciones personalizadas

Las instrucciones personalizadas permiten proporcionar contexto y preferencias a Copilot para que pueda entender mejor tu estilo de codificación y tus requisitos. Puedes especificar convenciones de codificación preferidas, bibliotecas e incluso los tipos de comentarios que quieres incluir. Puedes crear instrucciones para todo el repositorio o para tipos de archivo concretos y proporcionar contexto a nivel de tarea.

Hay dos tipos de archivos de instrucciones:

- `.github/copilot-instructions.md`, un único archivo enviado a Copilot en **todas** las solicitudes del repositorio. Debe contener información a nivel de proyecto relevante para la mayoría de las solicitudes.
- Archivos `.github/instructions/*.instructions.md`, que proporcionan directrices para lenguajes, tipos de archivo o tareas concretas.

> [!NOTE]
> En el IDE, los archivos de instrucciones solo se utilizan para la generación de código en Copilot Chat, no para las finalizaciones de código ni las sugerencias de siguiente edición.
>
> Copilot Chat, Copilot CLI y el agente en la nube utilizan los archivos a nivel de repositorio y los archivos `*.instructions.md` con frontmatter `applyTo` al generar código.
>
> Por último, Copilot [admite archivos de instrucciones que usan otros estándares][custom-instructions-support], incluidos AGENTS.md y CLAUDE.md.

### Buenas prácticas para gestionar archivos de instrucciones

Una explicación completa de cómo crear archivos de instrucciones excede el alcance del taller. Los ejemplos del proyecto muestran un enfoque representativo:

- Mantén las instrucciones de `copilot-instructions.md` centradas en directrices a nivel de proyecto: descripción de lo construido, estructura del proyecto y estándares globales de codificación.
- Utiliza archivos `*.instructions.md` para instrucciones específicas de tipos de archivo (pruebas unitarias, componentes Astro, capa de datos) o tareas concretas.
- Utiliza lenguaje natural y directrices claras. Proporciona ejemplos de cómo debe verse el código y cómo no.

No existe una única forma de crear archivos de instrucciones, igual que no existe una única forma de utilizar la IA. Mediante la experimentación descubrirás qué funciona mejor.

> [!TIP]
> Todo proyecto que utilice GitHub Copilot debería tener una colección sólida de archivos de instrucciones. Al explorar los de este proyecto, verás archivos para muchos tipos de tareas, incluidos [cambios en la interfaz][ui-instructions] y [Astro][astro-instructions].
>
> Copilot también puede generar archivos de instrucciones. Cada superficie ofrece una forma diferente; por ejemplo, **Configure Chat → Generate Agent Instructions** en VS Code o `/init` en Copilot CLI.
>
> ¿Buscas plantillas o un punto de partida? Explora [awesome-copilot][awesome-copilot], un repositorio lleno de instrucciones, agentes personalizados y otros recursos.

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## Explorar los archivos de instrucciones personalizadas del proyecto

Dedica un momento a leer los archivos incluidos con el repositorio: hay un `copilot-instructions.md` principal y una colección de archivos `*.instructions.md`.

1. Abre `.github/copilot-instructions.md`.
2. Observa la breve descripción del proyecto y secciones como **Agent notes**, **Code standards**, **Scripts** y **Repository Structure**. En **Code standards**, observa la directriz anidada **GitHub Actions Workflows**.
3. Abre `.github/instructions` y explora los archivos. Verás instrucciones para Astro, la capa de datos de Drizzle, pruebas y mucho más.
4. Abre `.github/instructions/unit-tests.instructions.md`. El campo `applyTo` establece un glob relativo a la raíz del repositorio que determina los archivos afectados. Aquí, cualquier archivo de prueba TypeScript que coincida con `**/*.test.ts` se verá incluido.
5. Observa las instrucciones específicas para crear pruebas unitarias.
6. Por último, abre `.github/instructions/drizzle.instructions.md` y desplázate hasta el final. Observa los enlaces a otros archivos de instrucciones y a archivos existentes del proyecto. Esto permite dividir conjuntos grandes en archivos reutilizables y dirigir a Copilot hacia ejemplos.

> [!NOTE]
> La sección **Code formatting requirements** documenta los estándares del proyecto, pero todavía no exige documentación dentro del código. En los pasos siguientes añadirás reglas para comentarios TSDoc y encabezados de archivo.

## Crear una rama para los cambios

Sigamos una buena práctica y creemos una rama para estos cambios.

1. Vuelve al codespace del ejercicio anterior.
2. Abre una terminal pulsando <kbd>Control</kbd>+<kbd>\`</kbd> (Mac) o <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux).
3. Crea y cambia a una rama nueva:

   ```bash
   git checkout -b custom-instructions
   ```

## Utilizar Copilot Chat antes de actualizar las instrucciones

> [!TIP]
> **Abrir Copilot Chat**
>
> Antes de empezar los ejercicios siguientes, vuelve al codespace, abre el panel de Copilot Chat y selecciona **New Chat** para iniciar una conversación limpia. El modo y el modelo pueden variar según el ejercicio.

Para observar el impacto de las instrucciones personalizadas, comienza enviando un prompt con el archivo de instrucciones actual.

1. Cierra las pestañas abiertas en ejercicios anteriores para que Copilot solo tenga el contexto deseado.
2. Abre `src/lib/publishers.ts` para que Copilot sepa dónde debe vivir el helper.
3. Selecciona **Agent** en el selector de agentes de la vista Chat.

   ![Captura del selector de agentes en la vista Chat](../../../_images/shared-chat-mode-selector.png)

4. Envía el siguiente prompt:

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

5. Copilot explorará el proyecto y aplicará las actualizaciones de código, normalmente en el helper y sus pruebas.
6. Observa que el helper propuesto es una función tipada que recibe un cliente `db` como primer argumento y devuelve un array tipado de editoriales. Esto procede de las convenciones de capa de datos de `.github/instructions/drizzle.instructions.md`, aplicable a `src/lib/*.ts`.
7. Observa que el código propuesto **no tiene** comentarios TSDoc ni encabezado de comentario a nivel de archivo.

> [!CAUTION]
> Como Copilot es probabilístico, existe la posibilidad de que añada comentarios de documentación aunque no se lo hayas indicado. Si ocurre, no pasa nada: la mejora de consistencia después de actualizar las instrucciones sigue siendo el objetivo.

## Añadir un nuevo estándar al repositorio

Como hemos indicado, `.github/copilot-instructions.md` está diseñado para proporcionar información del proyecto a Copilot. Vamos a asegurarnos de que los estándares de codificación estén documentados.

1. Vuelve a abrir `.github/copilot-instructions.md`.
2. Localiza la sección **Code formatting requirements**, cerca de la línea 27. Documenta los estándares del proyecto, pero todavía no incluye una regla para la documentación dentro del código.
3. Añade las siguientes líneas de Markdown justo debajo de los estándares existentes:

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. Guarda `copilot-instructions.md`.

> [!TIP]
> Los archivos de instrucciones pueden crearse a nivel de repositorio para directrices globales o como archivos `*.instructions.md` para lenguajes, tipos de archivo o tareas concretas.

## Volver a ejecutar el prompt y observar el cambio

1. Vuelve a Copilot Chat y selecciona **New Chat** para limpiar el búfer.
2. Vuelve a `src/lib/publishers.ts`.
3. Envía el **mismo prompt**:

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

4. Observa que el archivo propuesto comienza con un bloque de comentarios similar a:

   ```typescript
   /**
    * Publisher data-access helpers for the Tailspin Toys Crowd Funding platform.
    * Provides functions to retrieve publisher information from the database.
    */
   ```

5. Observa que la función propuesta incluye ahora un comentario TSDoc similar a:

   ```typescript
   /**
    * Returns a list of all publishers with their id and name.
    *
    * @param db - The Drizzle database client.
    * @returns A promise that resolves to an array of publisher objects.
    */
   ```

Acabas de orientar a Copilot para que siga un nuevo estándar del proyecto y lo aplique a código real sobre el que se basará el siguiente ejercicio.

## Confirmar las instrucciones y enviar la rama

Los archivos de instrucciones se gestionan como cualquier otro recurso del repositorio.

1. Abre una terminal pulsando <kbd>Control</kbd>+<kbd>\`</kbd> (Mac) o <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux).
2. Confirma que están presentes la actualización de instrucciones y los cambios del helper:

   ```bash
   git status
   ```

3. Prepara y confirma la actualización de instrucciones y todos los archivos modificados por Copilot:

   ```bash
   git add .github/copilot-instructions.md src/lib/publishers.ts
   # If git status shows additional supporting updates (for example tests), add those files too.
   git commit -m "Add doc comment standards and publishers helper foundation"
   ```

4. Envía la rama:

   ```bash
   git push -u origin custom-instructions
   ```

## Crear y combinar una solicitud de incorporación de cambios

Con la rama enviada, crea una solicitud de incorporación de cambios y asígnala a la incidencia del backlog relacionada con la actualización de instrucciones.

> [!NOTE]
> Esta es la primera vez que Copilot actuará en GitHub por ti. La plantilla ya conecta las herramientas de GitHub al espacio de trabajo. La primera vez que Copilot utilice una de ellas, VS Code puede pedirte que inicies sesión. Sigue las instrucciones para permitirlo.

1. Abre Copilot Chat dentro del codespace.
2. Pulsa <kbd>Control</kbd>+<kbd>Command</kbd>+<kbd>I</kbd> (Mac) o <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>I</kbd> (Windows/Linux) y asegúrate de que está seleccionado **Agent**.
3. Pide a Copilot que encuentre la incidencia relacionada con la actualización de instrucciones y cree una PR desde la rama actual:

   ```plaintext
   Find the issue related to updating the instructions file. Create a new PR from the current branch, highlight that the PR closes that issue, and include that we also added the publishers helper foundation for the upcoming filtering work.
   ```

4. Copilot buscará la incidencia y creará la PR.
5. Cuando se pida a **Allow** Copilot para ejecutar acciones de GitHub, revisa el comando y selecciona **Allow**.
6. Cuando se cree la PR, pide a Copilot que la combine y vuelva a `main` local:

   ```plaintext
   Merge the PR into main. Then return to main locally, and pull the latest code so we are up to date.
   ```

7. Cuando se solicite, permite a **Allow** que Copilot realice acciones de GitHub y comandos de shell en tu nombre; revisa el comando y selecciona **Allow** según corresponda.

Ya has creado y combinado una solicitud de incorporación de cambios con ayuda de GitHub Copilot.

## Resumen y pasos siguientes

Has explorado cómo Copilot obtiene contexto de los archivos de instrucciones de este proyecto y después has utilizado Copilot Chat en VS Code para:

- enviar un prompt de generación de código y observar qué produce Copilot con las instrucciones *existentes*;
- añadir un nuevo estándar global del repositorio a `.github/copilot-instructions.md`;
- volver a ejecutar el mismo prompt y observar cómo el código propuesto adopta el nuevo estándar;
- confirmar la actualización de instrucciones y la base del helper en `main` para que el siguiente ejercicio pueda aprovecharla.

A continuación, pondrás esas instrucciones en práctica en [el modo agente][next-lesson] mientras Copilot añade una nueva funcionalidad al código.

## Recursos

- [Archivos de instrucciones para personalizar GitHub Copilot][instruction-files]
- [Buenas prácticas para crear instrucciones personalizadas][instructions-best-practices]
- [5 consejos para escribir mejores instrucciones personalizadas para Copilot][copilot-instructions-five-tips]
- [Instrucciones personales para GitHub Copilot][personal-instructions]
- [Awesome Copilot: una colección de archivos de instrucciones y otros recursos][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-agent-mode/
[instruction-files]: https://code.visualstudio.com/docs/copilot/copilot-customization
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[personal-instructions]: https://docs.github.com/copilot/customizing-copilot/adding-personal-custom-instructions-for-github-copilot
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
[awesome-copilot]: https://github.com/github/awesome-copilot
