---
title: "Ejercicio 4 - Agentes personalizados"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## Qué son los agentes personalizados

Los [agentes personalizados][custom-agents-concept] de GitHub Copilot permiten crear asistentes de IA especializados para tareas o ámbitos concretos del flujo de desarrollo. Al definir agentes mediante archivos Markdown en `.github/agents`, puedes proporcionar a Copilot instrucciones específicas, buenas prácticas, patrones de codificación y conocimientos del dominio. Los equipos pueden codificar su experiencia en agentes reutilizables: un agente de accesibilidad que aplique [WCAG][wcag], un agente de seguridad que siga prácticas de codificación segura o un agente de pruebas que mantenga patrones coherentes.

Los agentes personalizados se definen mediante archivos Markdown en `.github/agents` del proyecto o de forma global en `~/.copilot/agents`. Cada archivo tiene frontmatter YAML con al menos `name` y `description`, seguido de un prompt Markdown que define el comportamiento, la experiencia y las instrucciones del agente.

### Agentes personalizados frente a habilidades de agente

Existe cierta superposición entre los agentes personalizados y las [habilidades de agente][agent-skills-concept]. Ambos se definen principalmente con archivos Markdown e indican a una IA cómo realizar operaciones. La separación más clara es: un **agente personalizado** es el trabajador y las **habilidades** son herramientas.

Los agentes tienen su propia ventana de contexto y están diseñados para orquestar habilidades y otros agentes. En este taller, el agente personalizado de accesibilidad revisa y actualiza el sitio conforme a las directrices de accesibilidad.

> [!NOTE]
> No existe una única forma «correcta» de crear un agente personalizado. Como ocurre con toda IA, prueba e itera para encontrar lo que funciona en tu entorno.

[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[agent-skills-concept]: https://docs.github.com/copilot/concepts/agents/about-agent-skills
[wcag]: https://www.w3.org/WAI/standards-guidelines/wcag/

## Escenario

Tailspin Toys quiere garantizar que su plataforma de financiación colectiva sea accesible para todos los usuarios, independientemente de su capacidad visual o sus preferencias. Los comentarios recientes indican que algunas personas encuentran difícil leer el tema oscuro actual debido al contraste insuficiente. El equipo de diseño ha solicitado un modo de alto contraste que los usuarios puedan activar y desactivar.

Como la accesibilidad es crítica, quieres asegurarte de que se implemente lo antes posible. Utilizarás un agente personalizado para generar la funcionalidad.

En este ejercicio:

- revisarás un agente personalizado de accesibilidad existente;
- utilizarás ese agente en Copilot Chat para implementar un modo de alto contraste.

## Revisar el agente personalizado de accesibilidad

Ya se ha creado un agente personalizado de accesibilidad para ti. Revisemos su contenido para entender cómo orientará a Copilot.

Vuelve al codespace, abre una terminal y cambia a una rama nueva basada en `main` para el trabajo de accesibilidad. Así mantendrás separada la PR de filtrado del ejercicio 3:

```bash
git checkout main
git pull
git checkout -b accessibility-vscode
```

1. Abre `.github/agents/accessibility.md`.
2. Observa el frontmatter YAML con los campos `name` y `description`.

> [!CAUTION]
> Los campos `name` y `description` del frontmatter son obligatorios.

3. Revisa las secciones siguientes:
   - responsabilidades principales al generar código para un sitio web accesible;
   - buenas prácticas de accesibilidad;
   - ejemplos de código en HTML, CSS y JavaScript;
   - errores y problemas habituales.

## Utilizar el agente personalizado en Copilot Chat

VS Code muestra todos los agentes definidos en `.github/agents` en el selector de agentes de la vista Copilot Chat.

> [!TIP]
> **Abrir Copilot Chat**
>
> Vuelve al codespace, abre el panel de Copilot Chat y selecciona **New Chat**. El modo y el modelo pueden variar según el ejercicio.

1. Selecciona **Agent** en el selector si aún no está activo.

   ![Captura del selector de agentes en la vista Chat](../../../_images/shared-chat-mode-selector.png)

2. Selecciona el selector de agentes situado bajo la vista de chat.
3. Selecciona **Accessibility agent** en la lista.
4. Envía el siguiente prompt:

   ```plaintext
   Add a high-contrast mode to the site. There should be a toggle for high contrast which the user can set, and the setting should persist across page reloads using local storage on the browser.
   ```

5. Copilot Chat se pondrá a trabajar: explorará el código, propondrá cambios y editará los archivos del proyecto.
6. Cada edición aparecerá en el chat con la ruta del archivo y un diff que podrás revisar.
7. El indicador **Files changed** se actualizará para mostrar los archivos modificados.

> [!NOTE]
> Este proceso puede tardar varios minutos. Copilot hará cambios reales en el repositorio y editará componentes Astro, CSS y pruebas relacionadas.

Revisarás y orientarás este trabajo en curso en el siguiente ejercicio.

## Resumen y pasos siguientes

Esta lección ha explorado los [agentes personalizados][custom-agents] de GitHub Copilot, asistentes especializados adaptados a tareas concretas. Los equipos pueden codificar su experiencia y estándares en agentes reutilizables que orientan a Copilot.

Has explorado:

- cómo se definen los agentes personalizados;
- cómo utilizar un agente personalizado en el modo agente de Copilot Chat.

A continuación, [supervisarás y orientarás el trabajo del agente][next-lesson], revisarás los cambios a medida que aparecen y añadirás un control de modo claro.

## Recursos

- [Información sobre agentes personalizados][custom-agents]
- [Crear agentes personalizados en el IDE][creating-custom-agents-ide]
- [Agentes personalizados en VS Code][custom-agents-vscode]
- [Configuración de agentes personalizados][custom-agents-config]
- [Agentes personalizados en awesome-copilot][awesome-copilot-agents]

---

| [← Lección anterior: Probar la funcionalidad con el servidor MCP de Playwright][previous-lesson] | [Siguiente lección: Supervisar y gestionar agentes →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-mcp/
[next-lesson]: ../5-managing-agents/
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[creating-custom-agents-ide]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/create-custom-agents-in-your-ide
[custom-agents-vscode]: https://code.visualstudio.com/docs/copilot/customization/custom-agents
[custom-agents-config]: https://docs.github.com/copilot/reference/custom-agents-configuration
[awesome-copilot-agents]: https://github.com/github/awesome-copilot/tree/main/agents
