---
title: "Ejercicio 2 - Agente en la nube de GitHub Copilot"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← Lección anterior: Instrucciones personalizadas][previous-lesson] |
|:--|

Probablemente haya muy pocas organizaciones que no tengan problemas con la deuda técnica. Puede tratarse de problemas de seguridad sin resolver, código heredado que necesita actualizaciones o solicitudes de funcionalidades que llevan tiempo en el backlog porque no ha habido tiempo para implementarlas. El agente en la nube de GitHub Copilot está diseñado para realizar tareas como actualizar código y añadir funcionalidades de forma autónoma. Cuando el agente termina su trabajo, genera una PR en borrador lista para que la revise una persona desarrolladora. Esto permite descargar tareas tediosas y acelerar el proceso de desarrollo, y libera a las personas desarrolladoras para centrarse en asuntos de mayor alcance.

Explorarás lo siguiente con el agente en la nube de Copilot:

- personalizar el entorno para generar código;
- garantizar que las operaciones se realicen de forma segura;
- la importancia de definir bien el alcance de las incidencias;
- asignar incidencias a Copilot.

## Escenarios

Tailspin Toys tiene algo de deuda técnica que le gustaría resolver. Los contratistas que crearon inicialmente la primera versión del sitio dejaron la documentación en un estado poco adecuado —de hecho, prácticamente no existe—. Como primer paso, quieren que se añadan comentarios TSDoc a todas las funciones exportadas de la aplicación.

Además, el equipo de diseño quiere mejorar el descubrimiento de juegos. Les gustaría que la página de detalles de cada juego mostrara juegos relacionados —otros títulos de la misma categoría— para que las personas pudieran seguir navegando. Aún no necesitan una implementación pulida: solo quieren algo que puedan utilizar para las pruebas de aceptación de la experiencia de usuario. Este bloqueo existe actualmente, aunque otras incidencias tienen una prioridad mayor.

Estos son dos ejemplos de tareas que pueden aplazarse fácilmente y que son adecuadas para asignar al agente en la nube de Copilot. El agente puede trabajar en ellas de forma asincrónica, permitiendo a la persona desarrolladora centrarse en otras tareas y volver después para revisar el trabajo de Copilot y comprobar que todo sea correcto.

## Presentación del agente en la nube de GitHub Copilot

[El agente en la nube de GitHub Copilot](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent#overview-of-copilot-cloud-agent-formerly-copilot-coding-agent) puede realizar tareas en segundo plano, de manera muy similar a como lo haría una persona desarrolladora. Y, igual que al trabajar con una persona, puede hacerse de varias formas, por ejemplo [asignando una incidencia de GitHub a Copilot](https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions). Una vez asignada, Copilot crea una solicitud de incorporación de cambios en borrador para seguir el progreso, prepara un entorno y comienza a trabajar en la tarea. Puedes consultar la sesión de Copilot mientras está en ejecución o después de completarse. Cuando esté lista para la revisión, te mencionará en la solicitud de incorporación de cambios.

## La importancia de instrucciones con un alcance claro

GitHub Copilot no sustituye el pensamiento: no permite saltarse esa fase. Incluso las operaciones aparentemente sencillas tienen complejidad al profundizar en ellas, así que [sé cuidadoso al definir el alcance de las tareas para el agente en la nube][cloud-agent-best-practices]. Trátalo como a una pareja de programación con IA: trabaja por etapas, aprende, experimenta y adapta el enfoque. Los fundamentos del desarrollo de software no cambian por la incorporación de IA generativa.

## Instrucciones personalizadas en este repositorio

Los ejercicios anteriores presentaron las instrucciones personalizadas y cómo orientan a Copilot. Si ya has realizado el taller práctico de instrucciones personalizadas, habrás visto `.github/copilot-instructions.md` en acción; si no, este es un buen momento para echarle un vistazo rápido. Antes de asignar trabajo al agente en la nube, consulta los archivos de instrucciones incluidos en este repositorio para reconocer su efecto más adelante.

Abre los siguientes archivos en la interfaz web de GitHub de tu repositorio o en un codespace si ya tienes uno en ejecución:

- `.github/copilot-instructions.md`: revisa la sección **Code standards**, especialmente las expectativas sobre las convenciones de TypeScript y los comentarios TSDoc.
- `.github/instructions/unit-tests.instructions.md`: observa el frontmatter `applyTo`, que limita estas instrucciones a los archivos `**/*.test.ts`.

Cuando asignes la incidencia `Code lacks documentation` al agente en la nube en la siguiente sección, observa la solicitud de incorporación de cambios resultante para localizar comentarios TSDoc, convenciones de TypeScript y encabezados de comentario. Estos elementos proceden de los archivos de instrucciones. Los volveremos a destacar al revisar las PR en un ejercicio posterior.

## Configurar el entorno de desarrollo del agente en la nube

Crear código, independientemente de quién lo haga, normalmente requiere un entorno concreto y scripts de configuración. Lo mismo ocurre al asignar tareas a Copilot, que las realiza de forma similar a una persona ingeniera de software.

El agente en la nube utiliza [GitHub Actions][github-actions] para preparar el entorno de trabajo. Puedes personalizarlo creando un [flujo de trabajo de configuración especial][setup-workflow], configurado en `.github/workflows/copilot-setup-steps.yml`, que se ejecuta antes de que Copilot empiece. Así puede acceder a las herramientas de desarrollo y dependencias necesarias. Esto ya está preparado para el taller para facilitar el flujo y permitir esta oportunidad de aprendizaje. Garantiza que Copilot tenga acceso a Node.js, las dependencias del proyecto, los binarios del navegador para las pruebas de extremo a extremo y la base de datos SQLite migrada y poblada para la aplicación Astro única:

```yaml
name: "Copilot Setup Steps"

# Permite probar los pasos de configuración desde la pestaña «Actions» del repositorio.
on: workflow_dispatch

env:
  ASTRO_TELEMETRY_DISABLED: "1"

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    # Usa los permisos mínimos necesarios para los pasos.
    permissions:
      # Si necesitas clonar el repositorio en tus pasos, por ejemplo, necesitarás este permiso.
      contents: read
    steps:
      - name: Checkout code
        uses: actions/checkout@v5

      # Configuración del frontend / aplicación: Node.js
      - name: Set up Node.js
        uses: actions/setup-node@v6
        with:
          node-version: "lts/*"
          cache: "npm"
          cache-dependency-path: "./package-lock.json"

      # Instala las dependencias de JavaScript
      - name: Install JavaScript dependencies
        run: npm ci

      # Instala los navegadores de Playwright
      - name: Install Playwright browsers
        run: npx playwright install --with-deps chromium

      # Migra y carga la base de datos SQLite local
      - name: Set up the database
        run: npm run db:setup
```

El archivo parece otro flujo de trabajo de GitHub, pero tiene algunos puntos clave:

- Contiene un único job llamado `copilot-setup-steps`.
- Este job se ejecuta en GitHub Actions antes de que Copilot comience a trabajar en la solicitud de incorporación de cambios.
- El desencadenador `workflow_dispatch` permite ejecutar manualmente el flujo de trabajo desde la pestaña **Actions** del repositorio.

## Añadir documentación

Aunque todos entienden la importancia de la documentación, muchos proyectos tienen información obsoleta o carecen de ella. Este tipo de deuda técnica suele quedar sin abordar, ralentiza la productividad y dificulta mantener el código o incorporar a nuevas personas al equipo. Por suerte, Copilot destaca creando documentación y esta es una incidencia adecuada para asignar al agente en la nube. Trabajará en segundo plano para generar la documentación necesaria. En un ejercicio posterior volverás a revisar su trabajo.

1. Ve al repositorio en github.com en una pestaña nueva del navegador.
2. Selecciona la pestaña **Issues**.
3. Selecciona **New issue**.
4. Selecciona **Blank issue**.
5. Establece el **Title** en `Code lacks documentation`.
6. Establece el **Description** en:

   ```plaintext
   Our organization has a requirement that functions and methods include TSDoc doc comments where helpful. Unfortunately, recent updates haven't followed this standard. We need to update the existing code to ensure doc comments are included where they clarify behavior.
   ```

7. Selecciona **Create**.
8. En el lateral derecho, selecciona **Assign to Copilot**.

   ![Asignar Copilot a una incidencia](../../../_images/shared-assign-copilot.png)

9. Selecciona **Assign**.

   ![Detalles de asignación de Copilot](../../../_images/ex4-assign-copilot-details.png)

10. Selecciona la pestaña **Pull Requests**.
11. Abre la solicitud de incorporación de cambios recién generada, cuyo título será similar a `[WIP]: Code lacks documentation`. Si no aparece inmediatamente, espera uno o dos minutos y actualiza la ventana.
12. Al cabo de unos minutos, deberías ver que Copilot ha creado una lista de tareas.

> [!NOTE]
> La lista de tareas puede tardar varios minutos en aparecer en la PR. Copilot prepara el entorno, ejecuta el flujo de trabajo indicado anteriormente, analiza el proyecto y determina el mejor enfoque para resolver el problema.

13. Revisa la lista y las tareas que va a completar.
14. Desciende por la línea temporal de la solicitud de incorporación de cambios y observa una actualización en la que Copilot ha comenzado a trabajar.
15. Selecciona el botón **View session**.

   ![Vista de sesión de Copilot](../../../_images/ex4-view-session.png)

> [!CAUTION]
> Puede que tengas que actualizar la ventana para ver el indicador actualizado.

16. Observa que puedes desplazarte por la sesión en directo y ver cómo Copilot resuelve el problema: explora el código, comprende el estado, piensa y decide el plan adecuado, y también crea código.

Este proceso tardará varios minutos. Uno de los objetivos principales del agente en la nube de Copilot es permitirle realizar tareas de forma asincrónica y liberarnos para centrarnos en otras cosas. Aprovecharemos esa función asignando otra tarea al agente y dirigiendo nuestra atención a escribir código para añadir funciones a la aplicación.

## Añadir una sección de juegos relacionados a la página de detalles

Como hemos destacado, una gran ventaja del agente en la nube de Copilot es la capacidad de dividir el trabajo: tú puedes centrarte en una tarea mientras él se ocupa de otra. Añadir una sección de juegos relacionados puede no requerir mucho tiempo, pero aun así podría utilizarse en otras tareas. ¡Asignémosla al agente en la nube!

1. Vuelve a tu repositorio en github.com.
2. Selecciona la pestaña **Issues**.
3. Selecciona **New issue**.
4. Selecciona **Blank issue**.
5. Establece el **Title** en `Show related games on the game details page`.
6. Establece el **Description** en:

   ```markdown
   We want to help people discover more games by showing related games on each game's details page. The design team wants to explore the UX and do some acceptance testing. Our requirements are:

   - Add a data-access helper in `src/lib/` that returns other games in the same category as a given game, excluding that game
   - Show a "Related games" section on the game details page that uses the helper
   - Handle the case where a game has no related games
   - There should be unit tests created for the new helper
   - Before creating the PR, ensure all tests pass
   ```

7. Selecciona **Create**.
8. En el lateral derecho, selecciona **Assign to Copilot**.

   ![Asignar Copilot a una incidencia](../../../_images/shared-assign-copilot.png)

9. Selecciona **Assign**.

Poco después, deberías ver ojos 👀 en el primer comentario de la incidencia, señal de que Copilot está trabajando.

![Copilot utiliza el emoji de ojos para indicar que está trabajando](../../../_images/ex4-issue-eyes-emoji.png)

¡Copilot está trabajando diligentemente en tu segunda solicitud! El agente en la nube funciona de forma similar a una persona ingeniera de software: no hace falta supervisarlo activamente, sino revisar el trabajo cuando termine. Centremos ahora nuestra atención en crear y utilizar agentes personalizados.

## Resumen y pasos siguientes

Esta lección ha explorado [el agente en la nube de GitHub Copilot][copilot-agents]. Con él puedes asignar incidencias a Copilot para que las complete de forma asincrónica. Puedes utilizar Copilot para resolver deuda técnica, crear funcionalidades o ayudar a migrar código de un framework a otro.

Has explorado:

- personalizar el entorno para generar código;
- garantizar que las operaciones se realicen de forma segura;
- la importancia de definir claramente el alcance de las incidencias;
- asignar incidencias a Copilot.

Mientras el agente trabaja diligentemente en segundo plano, podemos centrarnos en crear y utilizar agentes personalizados. [El agente en la nube también puede usar servidores MCP][cloud-agent-mcp] y tiene disponibles las instrucciones personalizadas que hemos explorado en módulos anteriores.

## Recursos

- [Información sobre el agente en la nube de Copilot][copilot-agents]
- [Asignar incidencias de GitHub a Copilot][assign-issue]
- [Buenas prácticas del flujo de configuración del agente en la nube][cloud-agent-best-practices]

| [Siguiente lección: Agentes personalizados →][next-lesson] |
|--:|

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[cloud-agent-mcp]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/extend-cloud-agent-with-mcp
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[github-actions]: https://docs.github.com/actions
