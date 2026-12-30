---
title: "Ejercicio 4 - Supervisar y gestionar agentes"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

En los últimos ejercicios has pedido al agente en la nube de Copilot que asumiera tres tareas distintas orientadas a mejorar la experiencia de usuario y añadir funcionalidad. Aunque el agente está diseñado para trabajar de forma asincrónica y autónoma, sigue siendo importante supervisar estas tareas.

Hay numerosas herramientas disponibles para gestionar tareas asignadas al agente en la nube, incluida [la página de agentes][agents-page] de GitHub.com. Desde este mission control puedes ver todas las tareas de agentes con solicitudes de incorporación de cambios abiertas, explorar las operaciones realizadas e incluso orientar una sesión en curso.

En esta lección:

- explorarás la página de agentes para supervisar las tareas del agente en la nube;
- orientarás una sesión en curso para solicitar funcionalidad adicional.

## Escenario

Después de asignar al agente la creación de un modo de alto contraste, el equipo decidió que sería buena idea añadir también un modo claro. Como ya se estaba trabajando en actualizar los estilos y añadir la funcionalidad de alternancia, parecía lógico incluir esta opción. Quieres orientar el trabajo del agente para que añada tanto el modo claro como el de alto contraste.

## Revisar las tareas del agente en la nube de Copilot

Veamos el estado actual de todas las tareas asignadas al agente en la nube de Copilot.

1. Ve a la [página de agentes de Copilot](https://github.com/copilot/agents).
2. Observa la lista de tareas, tanto en el panel principal como en el lateral. Deberías ver las tareas que has asignado a Copilot, entre ellas:
   - actualizar la documentación del código;
   - generar API para modificar juegos;
   - añadir un modo de alto contraste al sitio web.
3. Selecciona una de las tareas en ejecución. Revisa las tareas realizadas por Copilot. Estas pueden incluir:
   - extraer el código del repositorio;
   - crear el entorno de Copilot;
   - configurar servidores MCP;
   - realizar distintos pasos para completar la tarea asignada.

> [!NOTE]
> Los pasos exactos variarán según el estado del trabajo de Copilot y el enfoque utilizado.

4. Observa también el panel de solicitudes de incorporación de cambios situado a la derecha. Permite ver la PR y los archivos modificados para supervisarla con más detalle.

## Orientar al agente en la nube

Ahora que has visto las tareas activas, pidamos a Copilot que incluya la opción de modo claro mientras trabaja en el modo de alto contraste.

1. Selecciona la sesión relacionada con la incorporación del modo de alto contraste. El título exacto variará según el nombre utilizado por Copilot y el estado actual del trabajo.

   ![Sesión de accesibilidad en mission control](../../../_images/ex6-accessibility-session.png)

2. Observa la sesión durante unos minutos, hasta que indique que ha completado la configuración y comenzado el trabajo. Verás mensajes similares a los ejemplos siguientes.
3. En el diálogo **Steer active session while Copilot is working**, añade el siguiente prompt:

   ```plaintext
   While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
   ```

   ![Captura de la tarea del agente en la nube en la página de agentes con el diálogo de dirección de sesión activa resaltado](../../../_images/ex6-steer-cloud-agent-task.png)

4. Pulsa <kbd>Enter</kbd> para enviar el prompt.
5. Observa cómo Copilot reconoce el prompt y lo incorpora a su flujo.

## Dejar que Copilot haga su trabajo

Como antes, ¡Copilot se pondrá a trabajar en la tarea actualizada! Incorporará la nueva solicitud a su flujo después de completar el paso concreto en el que estaba trabajando cuando enviaste el mensaje.

Como antes, este proceso tardará varios minutos, así que es un buen momento para hacer una pausa y reflexionar sobre todo lo que has aprendido y explorado hasta ahora.

## Resumen y pasos siguientes

Esta lección ha explorado la página de agentes de Copilot, el centro desde el que supervisar y orientar las tareas del agente en la nube de GitHub Copilot. Desde este mission control puedes seguir todas las tareas activas y completadas, revisar el trabajo realizado e incluso redirigir tareas en curso para ajustar el alcance o proporcionar orientación adicional.

Has explorado:

- mission control y la página de agentes para supervisar las tareas del agente en la nube;
- la redirección de una sesión en curso para solicitar funcionalidad adicional.

Mientras Copilot completa el trabajo sobre las funciones de accesibilidad, podemos centrarnos en [iterar sobre las solicitudes de incorporación de cambios creadas por Copilot][next-lesson].

## Recursos

- [Página de agentes de Copilot][agents-page]
- [Información sobre agentes personalizados][custom-agents]

---

| [← Lección anterior: Agentes personalizados][previous-lesson] | [Siguiente lección: Iterar sobre el trabajo de Copilot →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
