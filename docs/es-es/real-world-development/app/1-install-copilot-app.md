---
title: "Lección 1 - Instala la aplicación de GitHub Copilot"
description: "Instala la aplicación de GitHub Copilot, conecta el repositorio creado a partir de la plantilla, explora el espacio de trabajo y prueba una conversación rápida."
authors:
  - geektrainer
lastUpdated: 2026-10-22
---

La **[aplicación de GitHub Copilot][about-copilot-app]** es una aplicación de escritorio para desarrollar con agentes. Está basada en GitHub Copilot CLI y se integra de forma nativa con GitHub, por lo que los repositorios, las ramas y los procesos de CI funcionan directamente. Está diseñada para flujos en los que diriges varios agentes en paralelo, cada uno en su propio espacio de trabajo aislado, en lugar de hacerlo todo tú mismo y automatizar tareas repetitivas. Ya tienes Node.js instalado y una copia del proyecto preparada. Ahora instalarás la aplicación y conectarás ese repositorio.

En esta lección:

- instalarás la aplicación de GitHub Copilot e iniciarás sesión.
- añadirás el proyecto a la aplicación desde su repositorio de GitHub.
- explorarás el espacio de trabajo, incluido el backlog que ha creado la plantilla.
- probarás una conversación rápida para conocer la aplicación.

## Escenario

Tu equipo está adoptando agentes de IA para gestionar un backlog cada vez mayor. La aplicación Copilot ofrece un lugar central para dirigir ese trabajo: elegir incidencias, ejecutar agentes, revisar cambios y combinar solicitudes de incorporación de cambios. En esta lección instalarás la aplicación, conectarás el repositorio y aprenderás a iniciar una conversación sobre el proyecto.

> [!NOTE]
> Necesitas un plan de Copilot apto: Copilot Free, Copilot Student o cualquier plan de pago (Pro, Pro+, Business o Enterprise). Si usas Copilot Business o Copilot Enterprise, el administrador debe mantener habilitada la directiva **GitHub Copilot app**.

## Instala y configura la aplicación de GitHub Copilot

El primer paso para usar la aplicación de GitHub Copilot es instalarla. Hay versiones para Windows, macOS y Linux. Instala la aplicación, autentícate y añade a la aplicación el repositorio de Tailspin Toys.

1. En un navegador, abre la [página principal de la aplicación de GitHub Copilot][download-app].
2. Descarga la aplicación para tu plataforma e instálala siguiendo las instrucciones de la página.
3. Abre la aplicación cuando termine la instalación.
4. Selecciona **Sign in to GitHub** y sigue los pasos para iniciar sesión con una cuenta de GitHub.com o GHE.com. Si usas GitHub Enterprise Cloud con residencia de datos, selecciona **GitHub Enterprise Cloud** e introduce el nombre de host `*.ghe.com` cuando se te solicite.

   Si usas GitHub Enterprise Server, primero completa la incorporación con tu cuenta en la nube. Después, abre **Settings**, selecciona **Accounts**, selecciona **Add account** y elige **GitHub Enterprise Server**. Sigue las indicaciones para autorizar la aplicación en el navegador, tal como se describe en la [guía para iniciar sesión en Enterprise Server][ghes-sign-in].

5. Si durante la incorporación se te pide que selecciones un repositorio, selecciona el repositorio Tailspin Toys que has creado a partir de la plantilla. También puedes omitir este paso y añadir el proyecto al terminar la incorporación.
6. Cuando se te solicite, elige un tema y termina el proceso de incorporación.
7. Busca el repositorio en **Sessions**, en la barra lateral. Si ya aparece, no tienes que volver a añadirlo.
8. Si todavía no has conectado el repositorio, selecciona **+** junto a **Sessions** para crear una sesión nueva y, después, selecciona **Add GitHub repository**. Usa el propietario y el nombre del repositorio que anotaste en la lección de requisitos previos.
9. Confirma que el repositorio aparece en la barra lateral. En la distribución que se muestra aquí, las carpetas del repositorio, como `tailspin-toys`, se agrupan en **Sessions** y cada una contiene sus sesiones.

## Explora el espacio de trabajo

Con el proyecto conectado, dedica un momento a conocer la aplicación. La barra lateral organiza el espacio de trabajo en varias áreas:

- **New**: como cabe esperar, permite iniciar una conversación nueva con Copilot.
- **Pull requests**: muestra tus solicitudes de incorporación de cambios mediante la integración nativa con GitHub. Puedes explorarlas, filtrarlas, comprobar el estado de CI y revisarlas sin salir de la aplicación.
- **Issues**: muestra tus incidencias de la misma forma. Puedes explorarlas, filtrarlas e iniciar una sesión a partir de una incidencia.
- **Automations**: contiene tareas guardadas de agentes que se ejecutan según una programación o a petición. Son útiles para gestionar listas de tareas, el mantenimiento periódico del proyecto u otras tareas repetitivas que quieras delegar. El resumen las incluye como siguiente paso, no como otro ejercicio del taller.
- **Customize**: permite añadir funciones a la aplicación Copilot mediante servidores MCP, complementos, habilidades y otros componentes. Lo usarás para configurar Playwright MCP.
- **Chats**: contiene conversaciones ligeras para preguntas y lluvias de ideas que no necesitan una rama ni un espacio de trabajo propio. Esta sección aparece después de iniciar tu primer chat. Si no la ves, selecciona **+** junto a **Sessions** para iniciar el primer chat.
- **Sessions**: agrupa las carpetas de repositorios y las sesiones de sus agentes. Selecciona el nombre de un repositorio, como `tailspin-toys`, para abrir su vista, o una sesión situada debajo para volver a la conversación. Cada sesión se ejecuta en su propio espacio de trabajo aislado, así que puedes usar varias a la vez sin que sus cambios interfieran. Iniciarás tu primera sesión al añadir las valoraciones con estrellas.

Explorarás el espacio de trabajo a medida que avances por el taller.

> [!TIP]
> Si tienes dudas, pregúntale a Copilot. Puede orientarte si no sabes cómo hacer algo o si quieres averiguar si es posible.

### Encuentra el backlog inicial

Es difícil encontrar un proyecto sin backlog, y Tailspin Toys no es una excepción. Exploremos el backlog que se creó al crear el repositorio a partir de la plantilla.

1. En la barra lateral, selecciona la carpeta del repositorio Tailspin Toys bajo **Sessions**, no una sesión concreta. Después, selecciona **Issues** en la navegación superior del repositorio.
2. Busca estas incidencias por título, sin presuponer sus números:

   - Allow users to filter games by category and publisher
   - Update our repository coding standards

3. Selecciona una incidencia para leer sus detalles. Cada incidencia permite iniciar una sesión de agente. Cuando termines el primer cambio rápido, empezarás por la incidencia de filtrado.

> [!NOTE]
> Las listas de **Issues** y **Pull requests** se filtran automáticamente para mostrar solo los elementos de los repositorios que has añadido a la aplicación Copilot. Si quieres ver elementos de trabajo de otros repositorios, añádelos también a la aplicación.

## Prueba una conversación rápida

Una buena forma de familiarizarte con la aplicación es usarla para aprender sobre la propia aplicación. Una **conversación rápida** es ideal: permite hacer una pregunta o proponer ideas sin crear una rama ni un árbol de trabajo, así que sirve para consultas breves y desechables, sin iniciar una sesión.

1. En la barra lateral, selecciona **+** junto a **Chats** para abrir una conversación nueva. Si aún no aparece **Chats**, selecciona **+** junto a **Sessions** para iniciar tu primer chat; después aparecerá **Chats**.
2. Pregunta a la aplicación cómo funcionan sus propias sesiones:

   ```plaintext
   How does the GitHub Copilot app use worktrees?
   ```

3. Lee la respuesta en la vista de conversación. Verás que cada sesión se ejecuta en su propio árbol de trabajo de Git aislado, lo que permite ejecutar varios agentes en paralelo sin que sus cambios interfieran. Puedes continuar la conversación o iniciar otra cuando quieras.

## Resumen y siguientes pasos

Enhorabuena. Has instalado la aplicación de GitHub Copilot, conectado el proyecto y explorado el espacio de trabajo. Has aprendido a:

- instalar la aplicación e iniciar sesión en GitHub.
- añadir un proyecto desde su repositorio de GitHub.
- explorar el espacio de trabajo y encontrar el backlog inicial en **Issues**.
- usar una conversación rápida para hacer una consulta breve.

A continuación, [iniciarás tu primera sesión de agente][next-lesson] para mostrar una valoración con estrellas en las tarjetas de juegos.

## Recursos

- [Acerca de la aplicación de GitHub Copilot][about-copilot-app]
- [Primeros pasos con la aplicación de GitHub Copilot][getting-started]
- [Trabajo con sesiones de agentes en la aplicación de GitHub Copilot][agent-sessions]

[next-lesson]: ../2-add-star-rating/
[about-copilot-app]: https://docs.github.com/copilot/concepts/agents/github-copilot-app
[getting-started]: https://docs.github.com/copilot/how-tos/github-copilot-app/getting-started
[agent-sessions]: https://docs.github.com/copilot/how-tos/github-copilot-app/agent-sessions
[download-app]: https://gh.io/app
[ghes-sign-in]: https://docs.github.com/enterprise-server@3.22/copilot/copilot-on-ghes/sign-in-on-copilot-app
