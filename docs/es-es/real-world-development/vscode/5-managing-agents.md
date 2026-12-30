---
title: "Ejercicio 5 - Supervisar y gestionar agentes"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← Lección anterior: Agentes personalizados][previous-lesson] |
|:--|

Cuando activas el modo agente de GitHub Copilot, trabaja de forma autónoma: explora el código, propone cambios, edita archivos y ejecuta comandos. Como el trabajo ocurre en tu equipo en tiempo real, Copilot Chat en VS Code muestra cada llamada a herramientas y cada edición. Puedes revisar cada diff en línea, aceptar o rechazar cambios individuales y orientar la conversación con prompts de seguimiento sin salir del editor.

En este ejercicio:

- supervisarás el trabajo del agente de accesibilidad en tiempo real;
- revisarás y aceptarás las ediciones propuestas;
- orientarás al agente durante la sesión para añadir un control de modo claro junto al de alto contraste.

## Escenario

El agente personalizado de accesibilidad utilizado en [el ejercicio 4][previous-lesson] está implementando el modo de alto contraste. Mientras avanza el trabajo, el equipo de diseño solicita una nueva función: quieren un control de modo claro para personas que encuentren demasiado oscuro el tema predeterminado. En lugar de iniciar una conversación desde cero, orientarás la sesión existente para ampliar el trabajo.

## Supervisar el progreso de Copilot

La vista de Copilot Chat muestra cada paso del agente: archivos explorados, comandos ejecutados y cambios propuestos. Cada edición aparece en el chat con un diff y controles **Keep** / **Undo**.

1. Vuelve a la vista de Copilot Chat del ejercicio 4.
2. Mientras el agente trabaja, desplázate por el chat para observar las llamadas a herramientas. Verás lecturas de archivos, ediciones y comandos de terminal.
3. Cuando el agente propose una edición, aparecerá un diff en línea:
   - Selecciona **Keep** para aceptar el cambio.
   - Selecciona **Undo** para revertirlo y permitir que el agente haga otro intento.
4. También puedes abrir el indicador **Files changed**, situado sobre el chat, para ver todos los archivos modificados en esta sesión.

> [!NOTE]
> Si una llamada a herramientas solicita permiso, por ejemplo para ejecutar un comando de terminal, el agente se pausa y muestra un mensaje **Allow**. Aprueba solo los comandos que te parezcan adecuados.

5. Espera a que el agente termine el modo de alto contraste. Deberías ver un mensaje final que resuma los cambios realizados.

## Orientar al agente para añadir el modo claro

Ahora que el modo de alto contraste está implementado, ampliarás la misma conversación para añadir un control de modo claro. Como continúas en la misma sesión, el agente conserva el contexto anterior: componentes modificados, enfoque de estilos y patrón de almacenamiento local.

1. En el campo de Copilot Chat, envía el siguiente prompt de seguimiento:

   ```plaintext
   Nice work! Now add a light-mode toggle alongside the high-contrast toggle. Light mode should follow the same pattern — persist via local storage and be accessible from the same area of the UI. The user should be able to enable high-contrast and light mode independently.
   ```

2. El agente retomará el trabajo, revisará los cambios existentes y propondrá nuevas modificaciones para el modo claro.
3. Revisa cada nueva edición del mismo modo que hiciste con el modo de alto contraste. Utiliza **Keep** o **Undo** en cada diff.
4. Si el agente toma una dirección no deseada, por ejemplo intenta refactorizar la interfaz de los controles de forma que no te guste, deténlo con el botón **Stop** junto al campo de chat y envía un mensaje aclaratorio.

> [!TIP]
> Orientar una sesión en curso es más rápido que empezar de cero. Utiliza prompts de seguimiento para solicitar ajustes («simplifica el CSS usando variables en lugar de duplicar selectores»), corregir el rumbo («no añadas un tercer control; integra el modo claro en el panel de configuración existente») o ampliar el alcance («añade también métodos abreviados de teclado para ambos controles»).

## Revisar los archivos modificados

Antes de confirmar el trabajo, haz una revisión rápida de todo lo que el agente ha tocado.

1. Abre la vista **Source Control** en VS Code.
2. Revisa la lista completa de archivos modificados. Deberías ver cambios en componentes Astro, estilos y pruebas relacionadas.
3. Abre algunos archivos modificados y recorre los diffs. Confirma que se reflejan los patrones de accesibilidad del agente personalizado: atributos ARIA, navegación por teclado, HTML semántico y persistencia mediante almacenamiento local.
4. Cuando estés satisfecho, prepara y confirma los cambios desde Source Control. Los publicarás en [la siguiente lección][next-lesson].

## Resumen y pasos siguientes

Has utilizado el modo agente de Copilot Chat para supervisar y orientar una sesión en curso: has revisado cada edición, aceptado o rechazado cambios y enviado prompts de seguimiento sin perder contexto.

En esta lección has explorado:

- la supervisión del trabajo de un agente en tiempo real;
- la aceptación y el rechazo de ediciones individuales;
- la orientación de una sesión en curso mediante prompts de seguimiento.

En [la siguiente lección][next-lesson] publicarás el trabajo de accesibilidad como solicitud de incorporación de cambios y revisarás los cambios producidos por el agente personalizado local a lo largo de este taller.

## Recursos

- [Copilot Chat en VS Code][copilot-chat-vscode]
- [Utilizar el modo agente][agent-mode]

---

| [← Lección anterior: Agentes personalizados][previous-lesson] | [Siguiente lección: Iterar sobre el trabajo de Copilot →][next-lesson] |
|:--|--:|

[previous-lesson]: ../4-custom-agents/
[next-lesson]: ../6-iterating/
[copilot-chat-vscode]: https://code.visualstudio.com/docs/copilot/chat/copilot-chat
[agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
