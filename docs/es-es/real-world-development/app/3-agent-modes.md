---
title: "Lección 3 - Modos de agente: Plan y Autopilot"
description: "Explora los modos de agente: usa Plan para acordar un enfoque, Autopilot para desarrollar el filtrado a partir de una incidencia e Interactive para revisar y verificar el resultado."
authors:
  - geektrainer
lastUpdated: 2026-10-22
---

Empezamos por añadir una función pequeña al proyecto, pero los cambios más grandes requieren un proceso más sólido. Por suerte, la aplicación de GitHub Copilot está diseñada para trabajar con los flujos existentes de una organización y ayudarnos a desarrollar lo que necesitamos de la forma adecuada. Esta es la primera de varias lecciones en las que seguirás un proceso habitual de desarrollo con agentes: partirás de una incidencia para crear una función, comprobarás que el código es válido y que la función se comporta según lo previsto y, finalmente, la combinarás correctamente en el proyecto.

> [!NOTE]
> Seguirás trabajando en la misma sesión a lo largo del flujo de desarrollo de la función. Normalmente se usarían sesiones o PR distintas para los diferentes tipos de archivos, pero en este taller simplificaremos el proceso para centrarnos en los conceptos principales.

En esta lección:

- iniciarás una sesión de agente nueva a partir de una incidencia de GitHub.
- definirás los requisitos en el modo **Plan**.
- implementarás la función nueva con el modo **Autopilot**.
- revisarás el código.
- validarás manualmente la función en un Canvas de navegador.

Mientras desarrollas esta función, actualizarás las instrucciones del repositorio, personalizarás la habilidad existente `quality-checks`, añadirás validación con MCP, crearás un agente de QA y abrirás la PR de la función.

## Escenario

El catálogo de Tailspin Toys crece y los visitantes necesitan filtrar los juegos por categoría y editorial. La incidencia del backlog describe la función, pero antes de programarla hay que acordar algunos detalles, como la combinación de categorías. Usarás el modo Plan para resolver esas decisiones y, después, autorizarás una implementación bien delimitada con Autopilot.

## Contexto

Incorporar agentes de programación con IA al flujo de desarrollo no cambia los principios básicos. ¡De hecho, los hace aún más importantes! La mayoría de los desarrolladores sigue un proceso parecido a este:

1. Abrir una incidencia registrada que describa el trabajo necesario.
2. Crear un plan de lo que se debe desarrollar.
3. Desarrollar y revisar el código.
4. Ejecutar las pruebas para validar el código.
5. Validar manualmente la nueva funcionalidad.
6. Crear una solicitud de incorporación de cambios (PR).
7. Cuando se haya revisado el código y el proceso de integración continua se complete correctamente, combinar el código.

> [!NOTE]
> Los detalles concretos varían según el equipo y la organización, pero la mayoría de los procesos siguen alguna variante de este patrón.

Al seguir este enfoque habitual, te aseguras de que el código generado por IA cumpla los requisitos y pase por el mismo proceso de revisión que el código escrito a mano.

## Modos de sesión

El **modo de sesión** controla el grado de autonomía del agente. Puedes configurarlo desde el menú desplegable situado debajo del campo del prompt y cambiarlo cuando quieras:

- **Interactive**: tú y el agente trabajáis en conjunto. El agente propone cambios y espera a que le indiques cómo continuar.
- **Plan**: el agente crea primero un plan. Debes revisarlo y aprobarlo antes de que ejecute los cambios.
- **Autopilot**: el agente trabaja con plena autonomía: escribe código, ejecuta pruebas e itera sin esperar indicaciones.

Empieza en el modo Plan, revisa el plan y, después, usa Autopilot para implementarlo.

## Inicia una sesión a partir de la incidencia

Antes de empezar, confirma que se ha combinado la PR de las valoraciones con estrellas y que tu `main` local está actualizada.

1. En la barra lateral, selecciona la carpeta del repositorio Tailspin Toys en **Sessions** y, después, selecciona **Issues** en la navegación superior del repositorio. Abre **Allow users to filter games by category and publisher**. Esta incidencia ya está incluida; no hace falta crear otra.
2. Selecciona **New session** y elige un **new working tree** basado en la rama `main` actualizada.

    ![Vista de una incidencia en la aplicación GitHub Copilot con una flecha que señala el botón New session](../../../_images/app-new-session-from-issue.png)

3. Confirma que la incidencia está asociada a la sesión y selecciona **Plan** en el selector de modo.

> [!NOTE]
> Si no se encuentra Node.js o npm, pide al agente que ejecute `node --version` y `npm --version`. Si funcionan en tu terminal, pero no en la sesión, comprueba la configuración de `PATH` o del administrador de versiones y cierra la aplicación por completo antes de volver a abrirla. Reintenta la operación y las comprobaciones fallidas; no reinstales npm solo porque el agente no lo encuentre.

## Planifica la función de filtrado

La planificación te permite revisar el enfoque antes de que Copilot escriba código. Como has empezado desde la incidencia, Copilot ya tiene el contexto de la solicitud. Envía:

```plaintext
Build this feature.
```

Responde a las preguntas de Copilot y compara el plan con los criterios de aceptación de la incidencia. Comprueba que incluya el filtrado por categoría y editorial, controles accesibles, cambios en el acceso a datos y pruebas. Aclara cualquier comportamiento que no esté definido, como la combinación de varias categorías o qué ocurre cuando no hay juegos coincidentes.

El plan debe incluir lint, pruebas unitarias, pruebas de extremo a extremo y comprobaciones de tipos con las herramientas existentes del proyecto. Céntrate en implementar y probar el filtrado; crearás la PR después de completar el flujo de calidad. Pide los cambios necesarios antes de aprobar el plan y ten a mano la URL de la incidencia y cualquier aclaración acordada para validar el resultado más adelante.

## Aprueba explícitamente Autopilot

Cuando estés conforme con el plan, selecciona **Approve and implement this plan** o la opción equivalente de tu versión. No des por sentado que al aprobarlo cambiará el modo: comprueba el indicador y confirma que muestra **Autopilot**.

Copilot empezará a implementar la función. Iterará siguiendo el plan establecido, generará código y ejecutará pruebas.

> [!NOTE]
> La aprobación puede iniciar la implementación de inmediato, así que revisa primero el plan. Si Copilot informa de dependencias ausentes o de un conflicto de puertos, resuelve el problema de configuración antes de considerar que las comprobaciones han terminado. Detén únicamente los servidores que hayas iniciado.

## Revisa y verifica la implementación

Como cualquier otro código, el código generado debe revisarse antes de combinarlo. Revisemos el código y ejecutemos el sitio para comprobar que todo funciona correctamente.

1. Abre **Changes** e inspecciona la implementación del filtrado y las pruebas.
2. Compara el resultado con la incidencia y las aclaraciones aprobadas, incluidas las combinaciones de categorías y editoriales. Comprueba que los cambios siguen las instrucciones del repositorio.
3. Revisa los resultados de lint, las pruebas unitarias, las pruebas de extremo a extremo y las comprobaciones de tipos. Una comprobación omitida no equivale a una superada.
4. Resuelve los errores y vuelve a ejecutar las comprobaciones afectadas antes de aceptar la implementación. La configuración de pruebas de extremo a extremo de Playwright compila y sirve una vista previa y puede reutilizar un servidor local; confirma que el servidor probado pertenece a este árbol de trabajo y no a una lección anterior.

## Explora la nueva funcionalidad

De acuerdo, el código parece correcto, pero ¿funciona? Iniciemos la aplicación como antes y abramos el sitio en un Canvas de navegador.

1. Envía este prompt para pedir a Copilot que inicie la aplicación y abra la página en el Canvas de navegador:

    ```plaintext
    Start the app and open it in the browser canvas.
    ```

2. En unos instantes, se iniciará la aplicación y se abrirá una ventana del navegador dentro de la aplicación Copilot.
3. Selecciona una categoría y confirma que los resultados coinciden. Borra el filtro, selecciona una editorial y confirma que aparecen sus juegos.
4. Combina los filtros de categoría y editorial y compara los resultados con la incidencia y el plan aprobado. Si se admiten varias categorías, comprueba que se combinen según lo acordado.
5. Prueba una combinación sin juegos coincidentes y comprueba el estado vacío. Borra o restablece los filtros y confirma que vuelve a aparecer la lista completa.
6. Cuando termines, pide a Copilot que detenga el servidor de desarrollo que inició para esta sesión:

    ```plaintext
    Stop the dev server and close the browser canvas.
    ```

## Conserva esta sesión para las siguientes lecciones

Todavía no crees ni combines la PR del filtrado. Conserva esta sesión, el árbol de trabajo y la rama para las lecciones 4 a 8. A continuación, aplicarás instrucciones personalizadas al código del filtrado y añadirás mejoras de habilidades y QA antes de crear y combinar la PR conjunta en la lección 8. Después de detener el servidor de desarrollo, puedes dejar la sesión inactiva y volver a ella en la siguiente lección.

## Resumen y siguientes pasos

Has usado distintos modos de agente para desarrollar y revisar una función. En esta lección:

- has iniciado una sesión de agente nueva a partir de una incidencia de GitHub.
- has definido los requisitos en el modo **Plan**.
- has implementado la función con el modo **Autopilot**.
- has revisado el código.
- has validado manualmente la función en un Canvas de navegador.

A continuación, veremos cómo generar código que siga las prácticas documentadas mediante [instrucciones personalizadas][next-lesson].

## Recursos

- [Trabajo con sesiones de agentes en la aplicación de GitHub Copilot][agent-sessions]

[next-lesson]: ../4-custom-instructions/
[agent-sessions]: https://docs.github.com/copilot/how-tos/github-copilot-app/agent-sessions
