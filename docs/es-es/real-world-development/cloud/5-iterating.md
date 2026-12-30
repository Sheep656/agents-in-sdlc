---
title: "Ejercicio 5: Iterar sobre el trabajo de GitHub Copilot"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← Lección anterior: Gestionar agentes][previous-lesson] |
|:--|

## Revisar el trabajo

A lo largo de este taller has trabajado con GitHub Copilot en varias tareas orientadas a mejorar la experiencia de usuario y añadir funcionalidad. Has pedido a Copilot que añada documentación al código, construya una funcionalidad de juegos relacionados para que el equipo de diseño pueda iterar y implemente funciones de accesibilidad, incluidos los modos de alto contraste y claro. Ahora exploraremos los cambios de código y, si hace falta, proporcionaremos comentarios a Copilot para mejorar su trabajo.

### Escenario

Como se ha destacado varias veces, los fundamentos del diseño de software y de DevOps no cambian por la incorporación de IA generativa. Siempre queremos revisar el código generado y seguir nuestro proceso habitual de DevOps. Con esa idea, revisemos las propuestas de GitHub Copilot para crear la documentación, la funcionalidad de juegos relacionados y las funciones de accesibilidad antes de habilitar la revisión para el resto del equipo.

## Seguridad y el agente en la nube de GitHub Copilot

Como el agente en la nube realiza tareas de forma asincrónica y sin supervisión directa, existen ciertas restricciones de seguridad para garantizar que todo sea seguro:

- Copilot solo tiene acceso de lectura al repositorio y acceso de escritura únicamente a la rama que utilizará para el código.
- El agente en la nube se ejecuta dentro de GitHub Actions y crea un entorno separado y temporal.
- Cualquier flujo de trabajo de GitHub Actions requiere la aprobación de una persona antes de ejecutarse.
- [El acceso a recursos externos está limitado de forma predeterminada][agent-firewall], incluidos los servidores MCP.

## Revisar la documentación generada

Empecemos explorando la primera solicitud de incorporación de cambios generada por el agente en la nube: la que añade documentación al código. Realizarás esta tarea mediante la interfaz habitual de PR en GitHub.com.

> [!NOTE]
> Al explorar la PR puede aparecer una advertencia indicando que GitHub Copilot está bloqueado por un firewall. Esto es esperado, porque Copilot tiene acceso limitado a recursos externos de forma predeterminada, incluidas las llamadas a servidores MCP externos. Si quieres, puedes [personalizar o desactivar el firewall del agente en la nube][agent-firewall].

1. Vuelve al repositorio en github.com.
2. Selecciona **Pull Requests**.
3. Abre la solicitud de incorporación de cambios titulada de forma similar a **Add missing documentation**.

> [!NOTE]
> Si Copilot todavía está trabajando en la tarea, la PR contendrá la etiqueta **[WIP]**. En ese caso, espera a que termine. Este proceso puede tardar unos minutos.

4. Cuando la solicitud esté lista, selecciona la pestaña **Files changed** y revisa los cambios.

   ![Pestaña Files changed](../../../_images/shared-pr-files-changed.png)

5. Explora el código actualizado, que incluye los nuevos comentarios TSDoc y otra documentación. Los cambios exactos variarán.

   Al revisar los cambios, busca comentarios TSDoc, convenciones de TypeScript y encabezados de comentario. Proceden de los archivos de instrucciones personalizados que revisaste al comenzar el ejercicio 2.

6. Si las actualizaciones parecen correctas, vuelve a la pestaña **Conversation** y desplázate hacia abajo.
7. Debería aparecer un indicador de flujos de trabajo que esperan aprobación.
8. Si los flujos esperan aprobación, selecciona **Approve and run workflows**.

   ![Aprobar y ejecutar flujos de trabajo](../../../_images/shared-approve-workflows.png)

9. Los flujos deberían pasar a la cola de comprobaciones de la solicitud de incorporación de cambios. Si todo va bien, las comprobaciones del proyecto para la aplicación Astro única finalizarán correctamente. Este proceso puede tardar varios minutos.

## Solicitar cambios a GitHub Copilot

Trabajar con Copilot en una solicitud de incorporación de cambios no es unidireccional. También puedes mencionar a Copilot en comentarios —como harías con otras personas del equipo— dentro de la PR o en comentarios en línea del código. Copilot verá esos comentarios y iniciará una nueva sesión para atenderlos. Como los resultados no son deterministas, no podemos proporcionar texto prescriptivo. Algunas ideas de cambios que puedes pedir incluyen:

- Añadir encabezados de comentario al principio de cada archivo de código con una breve descripción de su propósito.
- Añadir comentarios TSDoc a los archivos TypeScript y Astro.
- Crear un README que describa la estructura de la aplicación Astro.

1. Añade un comentario solicitando un cambio en la documentación generada y menciona a **@copilot**, como harías con cualquier persona usuaria. Utiliza una de las ideas anteriores u otra mejora que quieras ver en el código.
2. Selecciona **View session** para observar cómo Copilot realiza el trabajo. Observa cómo inicia una nueva sesión para aplicar las actualizaciones.
3. Puedes seleccionar **Back to pull request** para volver a la solicitud.

   ![Volver a la solicitud de incorporación de cambios](../../../_images/ex7-back-to-pr.png)

4. Cuando Copilot haya terminado los cambios, aparecerá una confirmación nueva en la PR.
5. Selecciona **Files changed** para revisar las modificaciones.

Puedes seguir iterando hasta quedar satisfecho. Entonces puedes convertir la PR de borrador a lista para revisión y combinarla en la rama principal.

![Convertir la PR en lista para revisión](../../../_images/ex7-ready-for-review.png)

## Revisar la funcionalidad de juegos relacionados

Volvamos a la PR que Copilot creó para resolver la incidencia sobre cómo mostrar juegos relacionados en la página de detalles.

1. Vuelve al repositorio en github.com.
2. Selecciona la pestaña **Pull Requests**.
3. Selecciona la PR cuyo título sea similar a **Show related games on the game details page**.
4. Selecciona **Files changed** para revisar el código generado.
5. Después de revisar las actualizaciones y confirmar que parecen correctas, vuelve a la pestaña **Conversation** y desplázate hacia abajo.
6. Debería aparecer un indicador de flujos de trabajo que esperan aprobación.
7. Si los flujos esperan aprobación, selecciona **Approve and run workflows**.

   ![Aprobar y ejecutar flujos de trabajo](../../../_images/shared-approve-workflows.png)

8. Los flujos deberían pasar a la cola de comprobaciones de la PR. Si todo va bien, las comprobaciones del proyecto para la aplicación Astro única finalizarán correctamente.
9. **Opcional:** puedes cambiar a esta rama en el Codespace para probar manualmente la funcionalidad de juegos relacionados. Ve al Codespace, abre el terminal y ejecuta:

   ```bash
   git fetch origin
   git checkout <branch-name>
   ```

Copilot ha creado la funcionalidad de juegos relacionados. Como antes, puedes trabajar de forma iterativa con el agente en la nube para solicitar actualizaciones. Por ejemplo, quizá quieras pedir a Copilot que cambie cuántos juegos relacionados se muestran o que garantice que se añaden encabezados de comentario y comentarios TSDoc. Recuerda que esta tarea se asignó antes de que actualizaras las instrucciones personalizadas. Como antes, puedes hacer estas solicitudes añadiendo un comentario nuevo en la pestaña **Conversation**, donde Copilot iniciará una nueva sesión.

## Revisar las funciones de accesibilidad

Por último, revisemos las funciones de accesibilidad implementadas mediante el agente personalizado. Esta PR debe incluir el modo de alto contraste asignado en el ejercicio 3 y el modo claro solicitado en mission control en el ejercicio 4.

1. Vuelve al repositorio en github.com.
2. Selecciona la pestaña **Pull Requests**.
3. Selecciona la PR cuyo título sea similar a **Add high contrast mode to website**.

> [!NOTE]
> Si Copilot todavía está trabajando en la tarea, la PR contendrá la etiqueta **[WIP]**.

4. Selecciona **Files changed** para revisar el código generado.
5. Revisa la implementación, prestando especial atención a:
   - los componentes de interfaz que permiten cambiar entre modos;
   - el uso de almacenamiento local para conservar las preferencias;
   - los cambios de CSS o estilos para los modos de alto contraste y claro;
   - los atributos de accesibilidad, como etiquetas ARIA y navegación por teclado;
   - el código JavaScript/TypeScript que gestiona el cambio de modo.

6. Después de revisar las actualizaciones y confirmar que parecen correctas, vuelve a la pestaña **Conversation**.
7. Debería aparecer un indicador de flujos de trabajo que esperan aprobación.
8. Si los flujos esperan aprobación, selecciona **Approve and run workflows**.
9. Las comprobaciones deberían pasar a la cola de la PR y, si todo va bien, finalizar correctamente.
10. **Opcional:** puedes cambiar a esta rama en el Codespace para probar manualmente las funciones de accesibilidad:

   ```bash
   git fetch origin
   git checkout <branch-name>
   ```

   Después, inicia la aplicación y prueba los controles de modos de alto contraste y claro en el navegador para comprobar que funcionan como se espera y que se conservan al recargar la página.

Observa cómo el agente personalizado de accesibilidad ha orientado a Copilot para implementar estas funciones siguiendo las buenas prácticas de accesibilidad. Si detectas problemas o mejoras, puedes mencionar a **@copilot** en un comentario para solicitar actualizaciones, igual que hiciste con las PR anteriores.

## Ejercicio opcional: sigue delegando

El agente en la nube funciona mejor cuando puedes asignarle elementos reales del backlog y dedicar tu atención a otra cosa. Para adquirir el hábito, crea algunas incidencias más en el repositorio y asígnalas a Copilot. Algunas ideas:

- crear un formulario de interés de patrocinadores en la página de detalles del juego;
- implementar paginación en la página de lista de juegos;
- añadir validación de entrada y gestión de errores en los helpers de acceso a datos.

## Resumen

Has completado el recorrido del agente en la nube. A lo largo de estas lecciones:

- **has inspeccionado los archivos de instrucciones incluidos en este repositorio** para observar su efecto en el resultado del agente;
- **has asignado incidencias al agente en la nube** y observado cómo prepara el entorno, planifica y ejecuta el trabajo de forma asincrónica;
- **has creado y utilizado un agente personalizado** de accesibilidad que añade modos de alto contraste y claro;
- **has utilizado la página de agentes de Copilot como mission control** para supervisar y orientar la sesión de accesibilidad mientras estaba en curso;
- **has revisado e iterado sobre las solicitudes de incorporación de cambios del agente**, mencionando a `@copilot` para solicitar cambios y aprobando flujos de trabajo.

## Revisión y pasos siguientes

Has completado el recorrido del agente en la nube. Si quieres seguir explorando, los otros recorridos complementan lo que has practicado aquí:

- [Recorrido de VS Code](../../vscode/) — explora el modo agente de Copilot Chat y la integración MCP directamente desde el IDE.
- [Recorrido de CLI](../../cli/) — entrega dos cambios revisados desde el terminal con los modos Plan y Autopilot, habilidades de agente, un agente personalizado de QA, Playwright MCP, Agent Merge y un puente opcional a `/delegate` para el agente en la nube.

En tu propio repositorio, prueba estas ideas:

- asignar una incidencia de refactorización o cobertura de pruebas al agente en la nube;
- crear un agente personalizado para otro ámbito;
- configurar `copilot-setup-steps.yml` para otra tecnología.

## Recursos

- [GitHub Copilot][github-copilot]
- [Información sobre agentes de Copilot][copilot-agents]
- [Asignar incidencias de GitHub a Copilot][assign-issue]
- [Buenas prácticas del flujo de configuración del agente en la nube][cloud-agent-best-practices]
- [Configurar el firewall del agente en la nube][agent-firewall]

---

| [← Lección anterior: Gestionar agentes][previous-lesson] |
|:--|

[github-copilot]: https://github.com/features/copilot
[cloud-agent-overview]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[agent-firewall]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall

[previous-lesson]: ../4-managing-agents/
