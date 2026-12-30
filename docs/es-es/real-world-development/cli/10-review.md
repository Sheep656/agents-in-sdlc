---
title: "Lección 10 - Repaso y pasos siguientes"
description: "Resume el flujo de trabajo de Copilot CLI, las dos solicitudes de incorporación de cambios, las personalizaciones reutilizables y otros recursos."
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

Has utilizado GitHub Copilot CLI en un flujo continuo de Tailspin Toys. Tú:

- has preparado un Codespace, instalado Copilot CLI, explorado el proyecto y encontrado la incidencia de filtrado inicial;
- has añadido valoraciones por estrellas, revisado el resultado en un navegador reenviado y combinado manualmente tu primera solicitud de incorporación de cambios (PR);
- has comenzado con la incidencia de filtrado, definido el enfoque en el modo Plan, construido la funcionalidad en el modo Autopilot y revisado el resultado en el modo Interactivo;
- has orientado al agente con instrucciones personalizadas, después has personalizado la habilidad existente `quality-checks` y la has utilizado para ejecutar pruebas unitarias, lint y comprobaciones de tipos;
- has añadido el servidor Model Context Protocol (MCP) de Playwright y lo has utilizado para explorar el filtrado en un navegador real;
- has creado y seleccionado un agente personalizado de control de calidad (QA) para evaluar requisitos, cobertura, resultados de habilidades y pruebas del navegador;
- has revisado el cambio completo de filtrado y autorizado Agent Merge para la PR de filtrado;
- has explorado comandos de barra para el contexto, los modelos, el uso compartido y la delegación opcional a la nube.

## Qué has entregado

El taller tiene dos hitos de PR, cada uno en su propia rama creada a partir de `main` actualizado:

1. **Valoraciones por estrellas:** muestra la `starRating` existente y un estado de «sin valorar» explícito en las tarjetas de juego.
2. **Flujo de filtrado y calidad:** implementa el filtrado, actualiza las instrucciones y aplícalas a la funcionalidad, personaliza el informe de `quality-checks`, crea un perfil QA e incluye las pruebas asociadas.

Desde la planificación del filtrado hasta la apertura de su PR, has utilizado la misma conversación y rama. Hemos combinado ese trabajo en una única PR para agilizar el taller.

## Distintos tipos de verificación

Has comprobado el código de varias maneras: pruebas automatizadas, la inspección manual del navegador y la exploración del navegador realizada por Copilot mediante MCP. La habilidad `quality-checks` ejecutó pruebas unitarias, lint y comprobaciones de tipos y mostró los resultados en el nuevo formato. QA reunió esos resultados con una revisión de los requisitos y la cobertura de las pruebas antes de la PR.

Las pruebas que se añaden deben cubrir lagunas reales; una ejecución de QA que no requiere nuevas pruebas puede ser correcta. Revisa el código y las pruebas antes de autorizar la combinación y actualiza las pruebas afectadas después de los cambios.

## Buenas prácticas

El contexto y las herramientas que proporcionas a Copilot determinan su trabajo. En este taller, has actualizado instrucciones, personalizado una habilidad, creado un perfil QA y configurado un servidor MCP. Reutiliza estas personalizaciones entre conversaciones y ajústalas a medida que cambien las necesidades de tu equipo. Las instrucciones establecen estándares; las habilidades describen tareas repetibles; los agentes personalizados definen roles especializados; y los servidores MCP conectan herramientas externas. Revisa los cambios reales y los resultados de las herramientas, no solo el resumen del agente.

Selecciona el **modo y el modelo** según la tarea. Utiliza **Plan** para definir el enfoque antes de construir, **Interactive** para mantenerte al tanto de cambios específicos y **Autopilot** para tareas bien acotadas. Elige un modelo más rápido para modificaciones rutinarias y uno más potente para trabajos complejos.

El contexto sigue siendo tan importante como la infraestructura. Explicar claramente *qué* quieres construir, *por qué* y *cómo* modifica significativamente el resultado.

## Más por explorar

Has cubierto el flujo principal. Estas son algunas funcionalidades adicionales de la CLI que merece la pena revisar:

- `/review` para pedir al agente de revisión de código que analice los cambios.
- `/rubber-duck` para comentar un problema y obtener otra perspectiva.
- `/fleet` para orquestar subtareas independientes en paralelo.
- `/worktree` para aislar una tarea independiente.
- `/delegate` para enviar una tarea a Copilot cloud agent.

## Pasos siguientes

¡La mejor manera de mejorar con cualquier herramienta es seguir utilizándola! Úsala para código de producción, proyectos personales o la pequeña aplicación que tienes en mente desde hace años y aún no has construido. Comparte tus aprendizajes con el equipo y aprende de los suyos. Y, como siempre, explora la documentación.

Si quieres ampliar Tailspin Toys desde el terminal, continúa con la serie opcional [Foundry Backer Concierge][foundry]. Para comparar otros entornos, explora el [taller de VS Code][vscode], el [taller de la aplicación GitHub Copilot][app] o el [taller de Copilot cloud agent][cloud].

## Recursos

- [Información sobre GitHub Copilot CLI][about-cli]
- [Referencia de comandos de Copilot CLI][cli-reference]
- [Personalizar Copilot CLI][customize-cli]
- [Gestionar solicitudes de incorporación de cambios con Copilot CLI][manage-prs]

[previous-lesson]: ../9-cli-power-tools/
[foundry]: ../8-foundry-agent/
[vscode]: ../../vscode/
[app]: ../../app/
[cloud]: ../../cloud/
[about-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[customize-cli]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
