---
title: "Ejercicio 1 - Instrucciones personalizadas (Agente en la nube)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← Lección anterior: Requisitos previos][previous-lesson] · [Siguiente lección: Agente en la nube de Copilot →][next-lesson]

El contexto es clave al trabajar con IA generativa. Si una tarea debe realizarse de una forma concreta, o Copilot necesita información de fondo, debes asegurarte de que ese contexto esté disponible. Los [archivos de instrucciones][instruction-files] permiten proporcionar esa orientación, de manera que Copilot entienda no solo *qué* debe hacer, sino *cómo* debe hacerlo.

En este ejercicio:

- explorarás cómo el contexto específico del proyecto, las directrices de codificación y los estándares de documentación llegan a Copilot mediante instrucciones personalizadas del repositorio y archivos de instrucciones con ámbito de ruta;
- añadirás un nuevo estándar a nivel de repositorio en `.github/copilot-instructions.md`.

> [!NOTE]
> A diferencia de los recorridos de VS Code y CLI, aquí no ejecutarás un prompt de *antes/después*. El agente en la nube de Copilot trabaja de forma asincrónica en incidencias de GitHub, por lo que es más difícil mostrar el impacto lado a lado en tiempo real. Observarás la influencia del archivo de instrucciones más adelante, al revisar las solicitudes de incorporación de cambios que genere el agente.

## Archivos de instrucciones

### Escenario

Como corresponde a un equipo de desarrollo responsable, Tailspin Toys tiene directrices y requisitos para sus prácticas de desarrollo. Estos incluyen:

- La capa de datos siempre debe tener pruebas unitarias.
- La interfaz debe usar el modo oscuro y tener un aspecto moderno.
- El código debe incluir documentación en forma de comentarios TSDoc.
- Al principio de cada archivo debe haber un bloque de comentarios que describa su propósito.

Gracias a los archivos de instrucciones, garantizarás que Copilot tenga la información correcta para realizar las tareas conforme a las prácticas indicadas.

### Instrucciones personalizadas

Las instrucciones personalizadas permiten proporcionar contexto y preferencias a Copilot para que pueda entender mejor tu estilo de codificación y tus requisitos. Es una función potente que puede ayudarte a orientar a Copilot hacia sugerencias y fragmentos de código más relevantes. Puedes especificar las convenciones de codificación preferidas, las bibliotecas e incluso los tipos de comentarios que quieres incluir en el código. Puedes crear instrucciones para todo el repositorio o para tipos de archivo concretos y proporcionar contexto a nivel de tarea.

Hay dos tipos de archivos de instrucciones:

- `.github/copilot-instructions.md`, un único archivo de instrucciones enviado a Copilot en **todas** las solicitudes del repositorio. Debe contener información a nivel de proyecto: contexto relevante para la mayoría de las solicitudes enviadas a Copilot desde el chat o la CLI. Puede incluir la tecnología utilizada, una descripción general de lo que se construye, buenas prácticas y otras directrices globales.
- Los archivos `.github/instructions/*.instructions.md` se pueden crear para tareas o tipos de archivo concretos. Permiten proporcionar directrices para lenguajes determinados, como TypeScript o Astro, o para tareas como crear un componente de interfaz o un conjunto nuevo de pruebas unitarias.

> [!NOTE]
> Al trabajar en el IDE, los archivos de instrucciones solo se utilizan para generar código en Copilot Chat, no para las finalizaciones de código ni las sugerencias de siguiente edición.
>
> Copilot Chat, Copilot CLI y el agente en la nube de Copilot utilizan los archivos a nivel de repositorio y los archivos `*.instructions.md` (con frontmatter `applyTo`) al generar código.
>
> Por último, Copilot [admite archivos de instrucciones que utilizan otros estándares][custom-instructions-support], incluidos los archivos AGENTS.md y CLAUDE.md.

### Buenas prácticas para gestionar archivos de instrucciones

Una explicación completa de cómo crear archivos de instrucciones excede el alcance de este taller. Sin embargo, los ejemplos proporcionados en el proyecto muestran un enfoque representativo:

- Mantén las instrucciones de `copilot-instructions.md` centradas en directrices a nivel de proyecto, como la descripción de lo que se construye, la estructura del proyecto y los estándares globales de codificación.
- Utiliza archivos `*.instructions.md` para proporcionar instrucciones específicas de tipos de archivo (pruebas unitarias, componentes Astro, capa de datos) o tareas concretas.
- Utiliza lenguaje natural y mantén las directrices claras. Proporciona ejemplos de cómo debe y no debe verse el código.

No existe una única manera de crear archivos de instrucciones, igual que no existe una única manera de utilizar la IA. Mediante la experimentación descubrirás qué funciona mejor para tu proyecto.

> [!TIP]
> Todos los proyectos que utilizan GitHub Copilot deberían contar con una colección sólida de archivos de instrucciones. Al explorar los de este proyecto, quizá observes archivos para muchos tipos de tareas, incluidos [cambios en la interfaz][ui-instructions] y [Astro][astro-instructions].
>
> Copilot también puede ayudarte a generar archivos de instrucciones. Cada superficie ofrece una forma distinta de hacerlo: por ejemplo, **Configure Chat → Generate Agent Instructions** en VS Code o `/init` en Copilot CLI. La lección correspondiente indicará cuándo corresponde.
>
> ¿Buscas plantillas o un punto de partida? Explora [awesome-copilot][awesome-copilot], un repositorio lleno de archivos de instrucciones, agentes personalizados y otros recursos.

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## Explorar los archivos de instrucciones personalizadas del proyecto

Dedica un momento a leer los archivos de instrucciones incluidos con este repositorio. Hay un archivo principal `copilot-instructions.md` y una colección de archivos `*.instructions.md` para distintas tareas. Ábrelos en tu editor o en la interfaz web de GitHub.

1. Abre `.github/copilot-instructions.md`.
2. Explora el archivo, fijándote en la breve descripción del proyecto y en secciones como **Agent notes**, **Code standards**, **Scripts** y **Repository Structure**. En **Code standards**, observa la directriz anidada **GitHub Actions Workflows**. Se aplica a todas las interacciones que tengas con Copilot.
3. Abre la carpeta `.github/instructions` y explora su contenido. Verás instrucciones para archivos Astro, la capa de datos de Drizzle, pruebas y mucho más.
4. Abre `.github/instructions/unit-tests.instructions.md`. Observa el campo `applyTo` situado al principio: establece un glob relativo a la raíz del repositorio que determina a qué archivos se aplican las instrucciones. En este caso, cualquier archivo de prueba TypeScript que coincida con `**/*.test.ts` se verá afectado.
5. Observa las instrucciones específicas para crear pruebas unitarias en este proyecto.
6. Por último, abre `.github/instructions/drizzle.instructions.md` y desplázate hasta el final. Observa los enlaces a otros archivos de instrucciones, como `unit-tests.instructions.md`, y a archivos existentes del proyecto. Esto permite dividir conjuntos de instrucciones mayores en archivos reutilizables más pequeños y dirigir a Copilot hacia ejemplos que seguir al generar código. Las rutas de esa sección son relativas al archivo de instrucciones y no a la raíz del repositorio.

> [!NOTE]
> La sección **Code formatting requirements** de `copilot-instructions.md` documenta los estándares de codificación del proyecto, pero todavía no exige documentación dentro del código. En los pasos siguientes añadirás reglas para los comentarios TSDoc y los encabezados de comentario a nivel de archivo.

## Añadir un nuevo estándar al repositorio

El siguiente paso es la única edición que realizarás aquí: añade una regla global que exija que la documentación viva en el código como comentarios TSDoc y como encabezado de comentario a nivel de archivo. El agente en la nube recogerá esta regla cuando trabaje en las incidencias que le asignes más adelante en este recorrido.

Antes de editar, prepara una rama (el agente en la nube leerá tus instrucciones desde la rama a la que apunte la incidencia, pero mantendrás los cambios confirmados de forma clara):

1. Desde el terminal del codespace, crea y cambia a una rama nueva:

   ```bash
   git checkout -b custom-instructions-cloud
   ```

Como hemos visto, `.github/copilot-instructions.md` está diseñado para proporcionar información del proyecto a Copilot. Vamos a asegurarnos de que los estándares de codificación del repositorio queden documentados para mejorar las sugerencias de código.

1. Vuelve a abrir `.github/copilot-instructions.md`.
2. Localiza la sección **Code formatting requirements**, que debería estar cerca de la línea 27. Observa que documenta los estándares de codificación del proyecto, pero todavía no incluye una regla sobre documentación dentro del código, motivo por el que el helper generado no tenía comentarios TSDoc.
3. Añade las siguientes líneas de Markdown justo debajo de los estándares existentes para indicar a Copilot que añada encabezados de comentario a nivel de archivo y comentarios TSDoc:

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. Guarda `copilot-instructions.md`.

> [!TIP]
> Como has visto en la lección anterior, los archivos de instrucciones pueden crearse a nivel de repositorio (`.github/copilot-instructions.md`) para directrices globales o como archivos `*.instructions.md` para lenguajes, tipos de archivo o tareas concretos. El archivo a nivel de repositorio es el lugar adecuado para estándares globales del proyecto, como la regla de comentarios de documentación que acabas de añadir.

## Confirmar, enviar y combinar la actualización de instrucciones

El agente en la nube lee los archivos de instrucciones desde la rama a la que apunta la incidencia. Cuando asignes una incidencia a Copilot en el próximo ejercicio, Copilot partirá de `main`, así que los cambios en las instrucciones deben llegar a `main` para que el agente pueda recogerlos.

1. Prepara y confirma los cambios:

   ```bash
   git add .github/copilot-instructions.md
   git commit -m "Add doc comment and file-header standards to copilot instructions"
   ```

2. Envía la rama:

   ```bash
   git push -u origin custom-instructions-cloud
   ```

3. Abre una solicitud de incorporación de cambios desde `custom-instructions-cloud` hacia `main` en github.com y combínala. Después, el agente en la nube leerá estas instrucciones al trabajar en las incidencias asignadas en el siguiente ejercicio.

> [!TIP]
> Si prefieres trabajar directamente en `main` para este taller, puedes omitir la rama y confirmar directamente en `main`. La rama se incluye aquí para que el taller siga la forma en que se manejaría en un proyecto real.

## Resumen y pasos siguientes

Has explorado cómo Copilot obtiene contexto de los archivos de instrucciones de este proyecto y has añadido un nuevo estándar global a `.github/copilot-instructions.md`. Verás ese estándar aplicado en las solicitudes de incorporación de cambios que genere el agente en la nube durante el resto de este recorrido.

A continuación, [asignarás tu primera incidencia al agente en la nube de Copilot][next-lesson].

## Recursos

- [Archivos de instrucciones para personalizar GitHub Copilot][instruction-files]
- [Buenas prácticas para crear instrucciones personalizadas][instructions-best-practices]
- [5 consejos para escribir mejores instrucciones personalizadas para Copilot][copilot-instructions-five-tips]
- [Awesome Copilot: una colección de archivos de instrucciones y otros recursos][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-cloud-agent/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
