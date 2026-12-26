---
title: "Ejercicio 2 - Añade funcionalidad con el modo de agente de Copilot"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

Incluso las actualizaciones más sencillas de una aplicación suelen requerir cambios en varios archivos y operaciones como ejecutar pruebas. El flujo habitual de un desarrollador implica localizar todos los archivos necesarios, hacer los cambios, ejecutar las pruebas, depurar, averiguar qué archivo se ha pasado por alto, hacer otra actualización... y así sucesivamente.

Para eso sirve el modo de agente de Copilot.

El modo de agente de Copilot está diseñado para trabajar con mayor autonomía en el IDE. Se comporta de forma similar a un desarrollador: primero explora la estructura existente del proyecto, realiza los cambios necesarios, ejecuta tareas como las pruebas y corrige automáticamente los problemas que encuentra. Veamos cómo usar el modo de agente para añadir nuevas funciones al sitio.

> [!NOTE]
> Aunque sus nombres sean parecidos, el modo de agente y el agente en la nube están diseñados para experiencias distintas. El modo de agente trabaja en el IDE y permite obtener comentarios e interactuar rápidamente. El agente en la nube trabaja de forma asíncrona, como un miembro del equipo; interactúas con él mediante incidencias y solicitudes de incorporación de cambios.

En este ejercicio aprenderás cómo:

- el modo de agente de Copilot puede explorar el proyecto, identificar archivos pertinentes y realizar cambios coordinados.
- el modo de agente de GitHub Copilot puede implementar funciones nuevas en la interfaz y la capa de datos.
- revisar los cambios y las pruebas que genera el modo de agente de Copilot antes de combinarlos en el código base.

## Escenario

Como aumenta la lista de juegos, quieres permitir que los usuarios los filtren por categoría y editorial. En el ejercicio anterior ya añadiste una función auxiliar para obtener las editoriales; ahora completarás el resto del trabajo en la capa de datos, la interfaz y las pruebas con el modo de agente de Copilot.

## Ejecuta el sitio web de Tailspin Toys

Antes de hacer cambios, exploremos el sitio web de Tailspin Toys para entender cómo funciona actualmente.

El sitio es una plataforma de financiación colectiva de juegos de mesa con temática de desarrollo. Permite mostrar juegos y sus detalles. Se trata de una única aplicación Astro que genera páginas HTML estáticas durante la compilación. Las páginas consultan directamente una base de datos SQLite local desde el frontmatter mediante Drizzle ORM; no hay una API backend independiente ni un framework de interfaz en el cliente. Las funciones auxiliares reutilizables de acceso a datos se encuentran en `src/lib/`, y la interactividad se añade con un pequeño elemento `<script>` de Astro con alcance limitado que usa las API estándar del DOM.

### Inicia el sitio web

Para facilitar la ejecución del sitio, hay disponible una tarea `npm run dev` que inicia el único servidor de desarrollo de Astro. Puedes ejecutarla en GitHub Codespaces siguiendo estos pasos:

1. Vuelve al codespace. Deberías estar en `main` tras el ejercicio anterior.
2. Abre un terminal nuevo en Codespace pulsando <kbd>Control</kbd>+<kbd>`</kbd> (Mac) o <kbd>Ctrl</kbd>+<kbd>`</kbd> (Windows/Linux).
3. Crea una rama nueva para este trabajo de filtrado y cámbiate a ella:

   ```bash
   git checkout main
   git pull
   git checkout -b filtering-vscode
   ```

4. Ejecuta el siguiente comando para iniciar el sitio:

   ```bash
   npm run dev
   ```

   Cuando el servidor de desarrollo de Astro esté listo, aparecerá un mensaje con la URL, similar al siguiente:

   ```bash
   🚀 Tailspin Toys is ready!
      Astro server: http://localhost:4321
      Press Ctrl-C to stop.
   ```

> [!NOTE]
> Si aparece un cuadro de diálogo que te pide abrir una ventana del navegador para `http://localhost:4321`, ciérralo seleccionando **x**.

5. Abre el sitio web manteniendo pulsada la tecla <kbd>Command</kbd> (Mac) o <kbd>Ctrl</kbd> (Windows/Linux) y seleccionando en el terminal la dirección del servidor Astro `http://localhost:4321`.

> [!NOTE]
> Si usas un codespace y seleccionas un enlace a la URL de localhost desde su terminal, se te redirigirá automáticamente a `https://<your-codespace-name>-4321.app.github.dev/`. Se trata de un túnel privado a tu codespace, que ahora aloja el servidor web.

### Explora el sitio web

Cuando el sitio esté en marcha, podrás explorar sus funciones principales:

- **Página principal**: muestra una lista de juegos de mesa con sus títulos, imágenes y descripciones.
- **Página de detalles del juego**: al seleccionar un juego, se abre su página de detalles, que ofrece más información, como el título, la descripción, la editorial y la categoría.

## Explora el backlog con Copilot

> [!TIP]
> **Abre Copilot Chat**
>
> Antes de empezar los ejercicios siguientes, vuelve al codespace, abre el panel de Copilot Chat y selecciona **New Chat** para iniciar una conversación nueva. El modo y el modelo varían según el ejercicio; cada paso los indica cuando corresponde.

La implementación inicial del sitio funciona, pero queremos ampliarla con nuevas capacidades. Empecemos por revisar el backlog. Al configurar el proyecto a partir de la plantilla, se creó automáticamente un backlog de incidencias. Pide a GitHub Copilot que te muestre esos elementos.

1. En el menú desplegable de agentes de la vista Chat, selecciona **Agent**. Este agente planifica e implementa cambios de forma autónoma en varios archivos, ejecuta comandos de terminal e invoca herramientas.

   ![Selector de agente en la vista Chat](../../../_images/shared-chat-mode-selector.png)

2. Selecciona **Claude Sonnet 4.5** en la lista de modelos disponibles.

> [!CAUTION]
> Los autores de este taller no muestran preferencia por un modelo concreto. Para crear el taller usamos Claude Sonnet 4.5 y lo incluimos en estas instrucciones con la esperanza de obtener sugerencias de código relativamente coherentes y ofrecer una buena experiencia. Sin embargo, como los modelos de lenguaje grandes (LLM) son probabilísticos, es posible que las sugerencias que recibas sean distintas de las que se describen aquí. Es normal y esperado.

> [!NOTE]
> Debido a la naturaleza probabilística de los LLM, Copilot puede usar un comando MCP distinto, pero debería poder completar la tarea.

3. Envía a Copilot este prompt para consultarle el backlog de incidencias:

   ```plaintext
   Please show me the backlog of items from my GitHub repository. Help me prioritize them based on those which will be most useful to the user.
   ```

4. Selecciona **Continue** para ejecutar el comando que muestra todas las incidencias.
5. Revisa la lista de incidencias generada.

Observa que Copilot también ha priorizado los elementos según cuáles cree que serán más útiles para los usuarios.

## Revisa los archivos de instrucciones

Antes de iniciar el agente para que genere código, conviene revisar el archivo de instrucciones que usarás para proporcionar contexto a Copilot. Utilizarás el archivo de [interfaz de usuario (UI)](https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md), que explica cómo abordar la incorporación de funciones al sitio.

1. En el codespace, ve a `.github/instructions/ui.instructions.md`.
2. Observa las pautas generales sobre cómo añadir funciones, entre ellas:
   - Una descripción general de la arquitectura.
   - Principios para diseñar componentes y facilitar las pruebas y la accesibilidad.
   - Enlaces a archivos de instrucciones específicos para distintos tipos de archivo, incluidos:
     - Astro
     - Tailwind CSS
     - Drizzle

> [!TIP]
> Los archivos de instrucciones pueden hacer referencia a otros archivos de instrucciones y a archivos del proyecto. Las rutas son relativas a la ubicación del archivo de instrucciones. Así se pueden reutilizar pautas, dividir instrucciones complejas en partes pequeñas y manejables, y aportar ejemplos y plantillas.

## Implementa la funcionalidad de filtrado

Para completar el filtrado, hay que realizar al menos tres cambios independientes en la aplicación:

- Añadir o perfeccionar el resto de la lógica de filtrado en la capa de datos (`src/lib/`).
- Añadir o actualizar las pruebas del comportamiento de filtrado.
- Actualizar la página de la lista de juegos para añadir la interfaz de filtrado.

Además, las pruebas deben ejecutarse y superarse antes de combinar los cambios en el código base. El modo de agente de Copilot puede encargarse de estas tareas. Añadamos la funcionalidad.

1. Puedes continuar en la conversación actual de Copilot o iniciar otra seleccionando **New Chat**.
2. Selecciona **Add Context**, **Instructions** y **ui** como archivo de instrucciones.

   ![Ejemplo de selección del archivo de instrucciones de la interfaz](../../../_images/ex3-select-instructions-file.png)

3. Confirma que **Agent** sigue seleccionado en el menú desplegable de agentes de la vista Chat.

   ![Selector de agente en la vista Chat](../../../_images/shared-chat-mode-selector.png)

4. Confirma que **Claude Sonnet 4.5** sigue seleccionado como modelo.
5. Pide a Copilot que implemente la funcionalidad según la incidencia relacionada del backlog:

   ```plaintext
   Please update the site to include filtering by publisher and category based on the requirements from the related GitHub issue in the backlog. A publishers helper already exists from the previous exercise, so preserve and refine that work as needed while completing the remaining data-layer, UI, and tests. Ensure all tests are passing before completion. The server is already running, so you do not need to start it up.
   ```

6. Observa cómo Copilot empieza por explorar el proyecto y localizar los archivos relacionados con la funcionalidad: las funciones auxiliares de la capa de datos, la interfaz y las pruebas. Después, modifica los archivos y ejecuta las pruebas.

   ![Copilot explora los archivos del proyecto](../../../_images/ex3-agent-mode-explores.png)

> [!NOTE]
> Copilot realizará varias tareas, como explorar el proyecto, modificar archivos y ejecutar pruebas. El proceso puede tardar unos minutos, según la complejidad de la tarea y del código base. Durante el proceso, quizá aparezcan los botones **Keep** y **Undo** en el editor. Cuando Copilot termine, cada cambio tendrá una opción **Keep** o **Undo**; no hace falta seleccionarlas mientras el agente siga trabajando.

7. Cuando Copilot te lo solicite, selecciona **Continue** para ejecutar las pruebas.

   ![Cuadro de confirmación para ejecutar las pruebas en el panel Copilot Chat](../../../_images/ex3-agent-mode-run-tests.png)

8. Es posible que haya pausas y que algunas pruebas fallen durante el proceso. No pasa nada: Copilot alterna entre generar código y ejecutar pruebas hasta completar la tarea y dejar de detectar errores.

   ![Sesión de Copilot Agent Mode completada en Chat](../../../_images/ex3-agent-mode-proposed-changes.png)

9. Explora el código generado y comprueba si hay posibles problemas.

> [!CAUTION]
> Recuerda que siempre es importante revisar el código generado por Copilot o cualquier otra herramienta de IA.

10. Vuelve al navegador con el sitio web en marcha y explora la nueva funcionalidad.
11. Cuando hayas confirmado que todo funciona y revisado el código, selecciona **Keep** en la ventana Copilot Chat.

## Resumen y siguientes pasos

Enhorabuena. En este ejercicio has aprendido a usar el modo de agente de GitHub Copilot para añadir capacidades al sitio web de Tailspin Toys. Has visto cómo:

- el modo de agente de GitHub Copilot implementa funciones nuevas en la interfaz y la capa de datos.
- el modo de agente de Copilot explora el proyecto, identifica archivos pertinentes y realiza cambios coordinados.
- revisar los cambios y las pruebas generados por el modo de agente de Copilot antes de combinarlos en el código base.

Ahora, [probaremos la función con el servidor MCP de Playwright][next-lesson] y abriremos una solicitud de incorporación de cambios.

### Ejercicio de exploración adicional: implementa la paginación

A medida que crezca la lista de juegos, será necesario añadir paginación. Usa las habilidades que has aprendido en este ejercicio y pide a Copilot que actualice el sitio para implementarla. Algunos aspectos que debes tener en cuenta:

- Sigue las prácticas recomendadas existentes, incluidos los archivos de instrucciones disponibles.
- Decide cómo implementar la paginación: por ejemplo, si el usuario podrá seleccionar el tamaño de página o si será fijo.
- Al escribir el prompt, proporciona a Copilot las pautas necesarias para que la implementación se ajuste a tus preferencias.
- Puede que tengas que iterar con GitHub Copilot, pedir cambios y proporcionar contexto. ¡Es lo habitual al trabajar con Copilot!

## Recursos

- [Modos Ask, Edit y Agent de Copilot: qué hacen y cuándo se usan][choose-mode]
- [Modo de agente en VS Code][vs-code-agent-mode]

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
[choose-mode]: https://github.blog/ai-and-ml/github-copilot/copilot-ask-edit-and-agent-modes-what-they-do-and-when-to-use-them/
[vs-code-agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
