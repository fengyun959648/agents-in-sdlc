---
title: "Lección 2 - Añade valoraciones con estrellas: una mejora rápida"
description: "Inicia tu primera sesión de agente en la aplicación GitHub Copilot, haz un cambio pequeño en las tarjetas de juegos y combínalo en tu primera solicitud de incorporación de cambios."
authors:
  - geektrainer
lastUpdated: 2026-10-22
---

Ya has recorrido el espacio de trabajo y usado una conversación rápida. Ahora iniciarás una **sesión de agente** y harás tu primer cambio en el proyecto. Será pequeño: los datos de los juegos ya incluyen una valoración con estrellas, pero aún no se muestra en las tarjetas de la página principal. Pedirás al agente que la muestre, revisarás el cambio y lo combinarás en tu primera solicitud de incorporación de cambios.

En esta lección:

- iniciarás una sesión de agente y aprenderás cómo está estructurada.
- pedirás al agente que haga un cambio pequeño y específico en el proyecto.
- revisarás el cambio en la vista de diff del espacio de trabajo.
- ejecutarás la aplicación en local para comprobar el cambio en el navegador.
- abrirás y combinarás tu primera solicitud de incorporación de cambios.

## Escenario

Cada juego de Tailspin Toys puede tener una valoración con estrellas, que ya aparece en su página de detalles. Sin embargo, las tarjetas de la página principal solo muestran el título, la categoría, la editorial y la descripción. Como ejercicio inicial, pedirás al agente que muestre en cada tarjeta la valoración existente: un cambio pequeño e independiente, perfecto para tu primera sesión.

## Anatomía de una sesión

Una **sesión** es una conversación con un agente que se ejecuta en su propio espacio de trabajo aislado. Cada sesión tiene un **árbol de trabajo de Git y una rama propios**, lo que permite ejecutar varias sesiones a la vez —por ejemplo, una para añadir una función y otra para corregir un error— sin que sus cambios interfieran. Las sesiones aparecen agrupadas por repositorio en la barra lateral; selecciona cualquiera para cambiar a ella.

En una sesión verás tres elementos: la **conversación** con el agente, la **actividad del agente con herramientas** que usa para explorar y editar archivos, y la lista de **archivos modificados** con sus diffs.

## Inicia una sesión y pide el cambio

Iniciemos una sesión nueva para explorar el proyecto e implementar la función. Durante la [configuración de la aplicación][prior-lesson], añadiste el proyecto desde su repositorio de GitHub. Ahora crearemos una sesión para ese repositorio y pediremos el cambio.

1. Vuelve a abrir la aplicación GitHub Copilot.
2. Selecciona **+** en la parte superior de la barra lateral para iniciar una sesión.
3. Selecciona `tailspin-toys` como repositorio.
4. Debajo del cuadro del prompt, elige un **new working tree** y el modo **Interactive**. Usa este prompt para solicitar el cambio:

    ```plaintext
    Show each game's starRating out of 5 in the game cards on the list page. If the rating is null, show "No rating yet". Keep the card layout as it is, add tests, and run the relevant checks.
    ```

5. Pulsa <kbd>Enter</kbd> para enviar el prompt a Copilot.

La aplicación Copilot empieza creando un árbol de trabajo nuevo, es decir, una copia aislada del proyecto. Después, explora el proyecto, localiza los archivos que debe actualizar para añadir la función y crea el código necesario. ¡Ya has añadido una función con Copilot app!

## Revisa el diff

Antes de combinar cualquier cambio generado por IA, aunque sea pequeño, debes revisarlo. Revisemos los cambios en la aplicación Copilot.

1. En la esquina superior derecha de la aplicación, selecciona **Toggle review panel**. En el panel que se abre, selecciona **Changes** para consultar los archivos modificados y sus diffs.

    ![Barra de herramientas superior de la aplicación GitHub Copilot con una flecha que señala el botón Toggle review panel situado a la derecha de Create PR](../../../_images/app-2-review-panel.png)

2. Deberías ver código añadido a `GameCard.astro`, el archivo principal que se usa para mostrar los detalles de los juegos. Debería parecerse al siguiente fragmento: muestra la valoración si está disponible y, si `starRating` es `null`, muestra «No rating yet».

   ```astro
   {game.starRating !== null ? (
       <span class="text-xs font-medium px-2.5 py-0.5 rounded bg-amber-900/60 text-amber-300" data-testid="game-rating">
           ★ {game.starRating} / 5
       </span>
   ) : (
       <span class="text-xs font-medium text-slate-500" data-testid="game-rating-empty">
           No rating yet
       </span>
   )}
   ```

> [!NOTE]
> Como Copilot, al igual que todas las herramientas de IA generativa, es probabilístico y no determinista, el código exacto puede variar. Sin embargo, debería ser bastante parecido.

## Comprueba los cambios

Antes de abrir un navegador, revisa los resultados de las comprobaciones automatizadas del agente. Confirma que las pruebas cubren una valoración numérica de `starRating` y el caso alternativo `null`. Si falta un requisito previo o se omite una comprobación, no lo des por válido; revisa cualquier solicitud de instalación antes de aprobarla.

No basta con leer el código y suponer que funciona. Pidamos a Copilot que abra el sitio para examinar la IU actualizada. Le pediremos que inicie el sitio web y lo abra en un Canvas de navegador.

> [!TIP]
> Un Canvas es un widget interactivo integrado en la aplicación Copilot. Más adelante explorarás Canvas personalizados e incluso crearás uno propio; por ahora, usaremos el Canvas de navegador incluido.

1. Envía este prompt para pedir a Copilot que inicie la aplicación y abra la página en el Canvas de navegador:

    ```plaintext
    Start the app and open it in the browser canvas.
    ```

2. En unos instantes, se iniciará la aplicación y se abrirá una ventana del navegador dentro de la aplicación Copilot.
3. Confirma que las tarjetas de juegos valorados muestran su valor sobre cinco.
4. Cuando termines, pide a Copilot que detenga el servidor de desarrollo que ha iniciado para esta sesión:

    ```plaintext
    Stop the dev server and close the browser canvas.
    ```

## Abre y combina tu primera solicitud de incorporación de cambios

Ya has creado la función. Ahora abre una solicitud de incorporación de cambios (PR) para combinar el código nuevo en el código base.

1. Selecciona **Create PR** en la esquina superior derecha.
2. Si se te solicita, selecciona **Sign in with your browser** y sigue los pasos para autenticarte.
3. Si Copilot indica que la directiva del repositorio requiere una incidencia relacionada antes de crear la PR, confirma que debe seguir ese proceso.
4. Copilot empezará a crear la PR.
5. Selecciona la burbuja **PR**, situada justo encima del chat, para abrir la PR en el panel de revisión. Desde allí puedes revisarla.
6. Cuando esté lista, selecciona **Ready to merge**.
7. En el nuevo cuadro de diálogo, selecciona **Merge pull request** para combinarla.

## Resumen y siguientes pasos

¡Enhorabuena! Has entregado tu primer cambio con la aplicación de GitHub Copilot. En concreto, has:

- iniciado una sesión de agente y aprendido cómo se estructuran las sesiones.
- indicado al agente que hiciera un cambio pequeño y específico en las tarjetas de juegos.
- revisado el cambio en la vista de diff del espacio de trabajo.
- ejecutado la aplicación en local para comprobar la valoración con estrellas en el navegador.
- abierto la PR 1, revisado sus comprobaciones y combinado la PR de forma explícita.

A continuación, [partirás de la incidencia de filtrado y usarás los modos Plan y Autopilot][next-lesson] para crear una función más amplia.

## Recursos

- [Trabajo con sesiones de agentes en la aplicación de GitHub Copilot][agent-sessions]
- [Acerca de la aplicación de GitHub Copilot][about-copilot-app]
- [Gestión de incidencias y solicitudes de incorporación de cambios con la aplicación de GitHub Copilot][managing-issues-prs]

[prior-lesson]: ../1-install-copilot-app/#instala-y-configura-la-aplicación-de-github-copilot
[next-lesson]: ../3-agent-modes/
[agent-sessions]: https://docs.github.com/copilot/how-tos/github-copilot-app/agent-sessions
[about-copilot-app]: https://docs.github.com/copilot/concepts/agents/github-copilot-app
[managing-issues-prs]: https://docs.github.com/copilot/how-tos/github-copilot-app/managing-issues-and-pull-requests
