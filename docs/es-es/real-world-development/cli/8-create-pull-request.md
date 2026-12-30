---
title: "Lección 8 - Crear y combinar la PR de la funcionalidad"
description: "Revisa juntos el filtrado, las instrucciones, la actualización de la habilidad, el perfil QA y las pruebas, después crea una PR y utiliza Agent Merge."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

La implementación del filtrado, las actualizaciones de las instrucciones, la actualización de la habilidad, el perfil de control de calidad (QA) y las pruebas están guardados en una rama. Ahora debes revisarlos juntos y abrir una solicitud de incorporación de cambios. Tú combinaste personalmente la solicitud de valoraciones por estrellas; esta vez permitirás que **Agent Merge** gestione el proceso.

> [!NOTE]
> Normalmente, dividiríamos la funcionalidad, las actualizaciones de instrucciones, la actualización de la habilidad y el agente QA en varias PR independientes. Para agilizar el taller, has mantenido todo el flujo de filtrado y calidad en una conversación y una rama, y todo ese trabajo se incluye en esta PR.

En esta lección:

- aprenderás qué es Agent Merge y cómo automatiza el ciclo de vida de la combinación;
- inspeccionarás el cambio completo de la funcionalidad y las pruebas de verificación;
- crearás la PR de filtrado;
- habilitarás Agent Merge solo después de la revisión y confirmarás que la PR se ha combinado.

## Escenario

A lo largo del flujo de filtrado, has utilizado Copilot para planificar, implementar y verificar una funcionalidad. Ahora Tailspin Toys quiere automatizar el trabajo restante de la PR sin dejar de mantener bajo el control del desarrollador la autorización de la combinación.

## Presentación de Agent Merge

**Agent Merge** automatiza el trabajo restante necesario para incorporar una solicitud de incorporación de cambios. Cuando lo habilitas, Copilot trabaja en los elementos que bloquean la PR —corrige las comprobaciones fallidas de integración continua (CI), responde a los comentarios de revisión y realiza un rebase cuando hace falta— y después habilita la combinación automática de GitHub cuando el repositorio lo permite.

Hasta este momento, tú mismo has seleccionado **Merge pull request**. Agent Merge puede asumir esa responsabilidad. Revisa el trabajo y decide si está listo antes de habilitar Agent Merge.

## Usar Agent Merge para gestionar la PR

Con todo el código creado, revisémoslo juntos, creemos la PR y permitamos que Agent Merge gestione el resto del proceso.

1. Vuelve al Codespace.
2. Abre el diálogo del agente introduciendo `/agent`.
3. Selecciona **Default** en la lista de opciones y pulsa <kbd>Enter</kbd>.
4. Crea una PR nueva mediante el comando `/pr create`.
5. Activa Agent Merge mediante `/pr agentmerge`.
6. Copilot supervisará el proceso de integración continua de la PR. Cuando todo finalice correctamente, realizará la combinación.
7. Comprueba que aparece un mensaje de Copilot similar a «PR #14 was squash-merged successfully».

> [!IMPORTANT]
> Agent Merge no omite aprobaciones obligatorias, protecciones de rama, colas de combinación, ajustes del repositorio ni permisos ausentes. Si está bloqueado, lee el motivo indicado y completa la combinación revisada manualmente cuando tu repositorio lo permita.

## Resumen y pasos siguientes

Has automatizado varias partes del proceso de desarrollo, incluida la generación de código, las pruebas y validaciones, y ahora el proceso de solicitudes de incorporación de cambios. Tú:

- has aprendido qué es Agent Merge y cómo automatiza el ciclo de vida de la combinación;
- has inspeccionado el cambio completo de la funcionalidad y las pruebas de verificación;
- has creado la PR de filtrado;
- has habilitado Agent Merge solo después de la revisión y confirmado que la PR se ha combinado.

A continuación, [explorarás otros comandos de barra útiles de Copilot CLI][next-lesson] para el contexto, los modelos, el uso compartido y la delegación opcional a la nube.

## Recursos

- [Gestionar solicitudes de incorporación de cambios con Copilot CLI][manage-prs]
- [Referencia de comandos de Copilot CLI][cli-reference]

[previous-lesson]: ../7-qa-agent/
[next-lesson]: ../9-cli-power-tools/
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
