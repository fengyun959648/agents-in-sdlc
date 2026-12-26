---
slug: es-es/real-world-development/app
title: "Aplicación de GitHub Copilot"
authors:
  - geektrainer
lastUpdated: 2026-10-22
---

La **[aplicación de GitHub Copilot](https://docs.github.com/copilot/concepts/agents/github-copilot-app)** es una aplicación de escritorio basada en Copilot CLI que integra el desarrollo con agentes en un único espacio de trabajo. Ofrece sesiones paralelas de agentes, modos de sesión intercambiables, Canvas compartidos y gestión nativa de incidencias y solicitudes de incorporación de cambios de GitHub, incluido **Agent Merge**, que gestiona el proceso de una PR: rebase, comentarios de revisión, correcciones de integración continua (CI) y combinación.

El taller sigue un flujo de trabajo continuo en Tailspin Toys:

1. Prepara el proyecto, instala la aplicación, conecta el repositorio y explora el espacio de trabajo y el backlog inicial.
2. Añade valoraciones con estrellas, revisa el resultado en el navegador y combina manualmente tu primera solicitud de incorporación de cambios (PR).
3. Parte de la incidencia de filtrado, define el enfoque en el modo **Plan**, desarróllalo en el modo **Autopilot** y revisa el resultado en el modo **Interactive**.
4. Actualiza las instrucciones del repositorio y aplícalas al trabajo de filtrado.
5. Personaliza la habilidad existente `quality-checks` y úsala para ejecutar las comprobaciones del proyecto.
6. Añade el servidor Playwright Model Context Protocol (MCP) y úsalo para explorar el filtrado en el navegador.
7. Crea un agente personalizado de control de calidad (QA) y úsalo para revisar los requisitos, la cobertura y las pruebas de verificación.
8. Revisa todo el cambio del filtrado y usa Agent Merge para la segunda PR.
9. Comprueba si Canvas está disponible; después, usa Database Explorer y crea y prueba un Canvas de triaje respaldado por el repositorio. Si las capacidades necesarias no están disponibles, registra el bloqueo y usa la alternativa de solo lectura o continúa con el resumen.

Para mantener el enfoque del taller, crearás dos PR: la de las valoraciones con estrellas y, después, la del filtrado, que incluirá las actualizaciones de instrucciones, la actualización de la habilidad, el perfil de QA y las pruebas. Inicia cada una desde `main` actualizada. El flujo de filtrado y calidad comparte una sesión, un árbol de trabajo y una rama para que puedas continuar con el mismo trabajo mientras exploras cada herramienta. El ejercicio final de Canvas se mantiene en su propia sesión para que puedas centrarte en crear y probar el espacio compartido sin repetir el proceso de la PR.

## Lecciones

| Lección | Tema | Descripción |
|--------|-------|-------------|
| [0. Requisitos previos][ex0] | Configuración | Instala Node.js y crea una copia del proyecto Tailspin Toys |
| [1. Instala la aplicación Copilot][ex1] | Configuración | Instala la aplicación, conecta el proyecto y explora el espacio de trabajo |
| [2. Añade valoraciones con estrellas: una mejora rápida][ex2] | Primer cambio | Muestra las valoraciones existentes y el estado sin valoración; después, combina la PR 1 |
| [3. Modos de agente: Plan y Autopilot][ex3] | Modos de agente | Planifica la función a partir de una incidencia, desarróllala con Autopilot y revísala en el modo Interactive |
| [4. Guía a Copilot con instrucciones personalizadas][ex4] | Contexto | Explora y actualiza las instrucciones y aplícalas al filtrado |
| [5. Personaliza y usa una habilidad de quality-checks][ex5] | Comprobaciones repetibles | Explora la habilidad existente, cambia el formato del informe y ejecútala |
| [6. Valida la funcionalidad con Playwright MCP][ex6] | Observación en el navegador | Configura MCP desde Customize e inspecciona el comportamiento del filtrado |
| [7. Crea y usa un agente de QA][ex7] | Requisitos y cobertura | Crea y selecciona un perfil especializado y reúne las pruebas de verificación finales |
| [8. Crea y combina la PR de la función][ex8] | Revisión y combinación | Revisa el filtrado, las instrucciones, la habilidad, el perfil de QA y las pruebas; después, usa Agent Merge para la segunda PR |
| [9. Explora y crea Canvas][ex9] | Colaboración | Usa Database Explorer y, después, crea y prueba un Canvas de triaje respaldado por el repositorio |
| [10. Resumen y siguientes pasos][ex10] | Resumen | Repasa el flujo de trabajo, los artefactos y otros recursos |

## Requisitos previos

Antes de asistir a este taller, asegúrate de tener:

- [ ] Una cuenta de GitHub con un plan **Copilot Student, Pro, Pro+, Business o Enterprise** activo
- [ ] Un equipo con **macOS, Linux o Windows**
- [ ] [Git instalado][install-git] en el equipo

> [!TIP]
> ¿No tienes un plan de pago? Los estudiantes cuya condición se haya verificado pueden obtener GitHub Copilot gratis a través de [GitHub Education][callout-student-plan-education]. El plan **Copilot Student** incluye el agente, MCP, la revisión de código y las funciones de Copilot CLI que se usan en este taller, por lo que puedes completar todos los recorridos con ese plan.

> [!NOTE]
> La aplicación Copilot se ejecuta en tu equipo, no en un codespace. En el [ejercicio de requisitos previos][ex0] instalarás Node.js y crearás una copia del proyecto antes de instalar la aplicación.

> [!NOTE]
> Si usas Copilot Business o Copilot Enterprise, el administrador debe mantener habilitada la directiva **GitHub Copilot app**. Esta configuración es independiente de la directiva de Copilot CLI.

## Primeros pasos

**[Empieza por los requisitos previos →][ex0]**

[ex0]: 0-prerequisites/
[ex1]: 1-install-copilot-app/
[ex2]: 2-add-star-rating/
[ex3]: 3-agent-modes/
[ex4]: 4-custom-instructions/
[ex5]: 5-agent-skills/
[ex6]: 6-mcp-playwright/
[ex7]: 7-qa-agent/
[ex8]: 8-create-pull-request/
[ex9]: 9-canvases/
[ex10]: 10-review/
[install-git]: https://github.com/git-guides/install-git
[callout-student-plan-education]: https://github.com/education/students
