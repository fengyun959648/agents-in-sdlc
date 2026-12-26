---
title: "Lección 8 - Crea y combina la PR de la función"
description: "Revisa el filtrado, las instrucciones, la actualización de la habilidad, el perfil de QA y las pruebas en conjunto; después, crea una PR y usa Agent Merge."
authors:
  - geektrainer
lastUpdated: 2026-10-22
---

La implementación del filtrado, las actualizaciones de instrucciones, la actualización de la habilidad, el perfil de control de calidad (QA) y las pruebas están guardados en una misma rama. Ha llegado el momento de revisarlo todo y abrir una solicitud de incorporación de cambios. Combinaste tú mismo la PR de las valoraciones con estrellas; esta vez permitirás que **Agent Merge** gestione el proceso.

> [!NOTE]
> Normalmente dividiríamos la función, las actualizaciones de instrucciones, la actualización de la habilidad y el agente de QA en varias PR. Para agilizar el taller, has mantenido todo el flujo de filtrado y calidad en una sola sesión y rama; todos esos cambios se incluirán en esta PR.

En esta lección:

- aprenderás qué es Agent Merge y cómo automatiza el ciclo de combinación.
- inspeccionarás toda la PR de la función y las pruebas de verificación.
- autorizarás Agent Merge solo después de revisar los cambios y confirmarás que la PR se ha combinado.

## Escenario

Durante el flujo de trabajo del filtrado, has usado Copilot para planificar, implementar y verificar una función. Ahora Tailspin Toys quiere automatizar el trabajo restante de la PR y mantener el control de la autorización para combinarla en manos del desarrollador.

## Presentación de Agent Merge

**Agent Merge** automatiza el trabajo restante para incorporar una solicitud de incorporación de cambios en la aplicación GitHub Copilot. Cuando lo habilitas, la sesión de la aplicación revisa la PR, resuelve los bloqueos —corrige las comprobaciones de integración continua (CI) que fallan, responde a los comentarios de revisión y vuelve a aplicar los cambios sobre la rama cuando es necesario— y la combina en cuanto GitHub lo permite. El proceso se ejecuta en segundo plano, continúa si reinicias la aplicación y se desactiva al combinarse la solicitud.

Hasta ahora has seleccionado **Merge pull request**. Agent Merge puede encargarse de esa responsabilidad, pero sigue necesitando tu autorización explícita para editar el código y combinar los cambios. Revisa las acciones permitidas y el trabajo antes de conceder el permiso para combinar.

## Usa Agent Merge para gestionar la PR

Ya has creado y revisado todo el código. Dejemos que Agent Merge gestione el proceso de la PR.

1. En el selector de agentes, selecciona **Default agent**.
2. Selecciona el menú desplegable junto a **Create PR**.
3. Selecciona **Agent Merge**. El botón cambiará a **Agent Merge**.
4. Selecciona el botón **Agent Merge** para iniciar el proceso. Elegir la opción en el menú desplegable no basta para iniciarlo.

Se iniciará el proceso de Agent Merge. El agente:

- creará la solicitud de incorporación de cambios con un título y una descripción.
- si has iniciado la sesión desde una incidencia, la mencionará en el cuerpo de la descripción.
- volverá a aplicar los cambios sobre la rama de destino o resolverá posibles conflictos de combinación.
- supervisará CI para confirmar que se superan todas las comprobaciones.
- supervisará los comentarios de otros desarrolladores o de la revisión de código de Copilot y hará los cambios necesarios para atenderlos.
- puede combinar la PR automáticamente cuando todo haya terminado correctamente.

Dejemos que Agent Merge combine también la PR cuando se hayan superado todas las comprobaciones.

5. Revisa el diff de la PR y las pruebas de verificación antes de conceder permiso para combinar.
6. Selecciona el menú desplegable junto a **Agent Merge**.
7. Comprueba que esté marcada la opción **Merge pull request**.
8. Pide explícitamente al agente que combine la PR:

    ```plaintext
    Merge the PR once all required checks and approvals pass. Do not bypass repository protections.
    ```

9. Supervisa el proceso y resuelve los bloqueos que se indiquen. Antes de continuar, confirma que el estado de la PR es **Merged**. Habilitar el permiso para combinar o tener un agente en ejecución no confirma que la combinación se haya completado.

> [!IMPORTANT]
> Agent Merge no omite las protecciones del repositorio ni los permisos que falten. Resuelve esos bloqueos antes de continuar.

## Resumen y siguientes pasos

Has automatizado varias partes del proceso de desarrollo: generar código, probarlo y validarlo, y gestionar la solicitud de incorporación de cambios. En concreto, has:

- aprendido qué es Agent Merge y cómo automatiza el ciclo de combinación.
- inspeccionado toda la PR de la función y las pruebas de verificación.
- autorizado Agent Merge solo después de revisar los cambios y confirmado que la PR se ha combinado.

A continuación, [usarás un Canvas existente y crearás uno de triaje][next-lesson] para explorar una forma más rica de inspeccionar, planificar y visualizar el trabajo con el agente.

## Recursos

- [Gestión de incidencias y solicitudes de incorporación de cambios con la aplicación de GitHub Copilot][managing-issues-prs]
- [Acerca de la aplicación de GitHub Copilot][about-copilot-app]

[next-lesson]: ../9-canvases/
[managing-issues-prs]: https://docs.github.com/copilot/how-tos/github-copilot-app/managing-issues-and-pull-requests
[about-copilot-app]: https://docs.github.com/copilot/concepts/agents/github-copilot-app
