---
title: "Lección 10 - Resumen y próximos pasos"
description: "Recapitula el flujo de trabajo de Copilot CLI, las dos solicitudes de incorporación de cambios, las personalizaciones reutilizables y otros recursos."
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

Has utilizado GitHub Copilot CLI a lo largo de un flujo de trabajo continuo con Tailspin Toys:

- preparaste un Codespace, instalaste Copilot CLI, exploraste el proyecto y encontraste la incidencia de filtrado preparada.
- añadiste valoraciones con estrellas y comprobaste el resultado en un navegador reenviado antes de combinar tu primera solicitud de incorporación de cambios.
- comenzaste desde la incidencia de filtrado, definiste el enfoque en el modo Plan, lo construiste en Piloto automático y lo revisaste en modo Interactivo.
- guiaste al agente con instrucciones personalizadas, personalizaste la habilidad `quality-checks` y la utilizaste para ejecutar pruebas unitarias, lint y comprobaciones de tipos.
- añadiste el servidor de Playwright MCP y lo utilizaste para explorar el filtrado en un navegador real.
- creaste y seleccionaste un agente personalizado de control de calidad para evaluar requisitos, cobertura, resultados de habilidades y evidencias del navegador.
- revisaste el cambio completo y autorizaste Agent Merge para la solicitud de filtrado.
- exploraste comandos rápidos para contexto, modelos, compartición y delegación opcional a la nube.

## Lo que has creado

El taller tiene dos solicitudes de incorporación de cambios:

1. **Valoraciones con estrellas:** muestra `starRating` y un estado explícito de sin valorar en las tarjetas de juegos.
2. **Filtrado y control de calidad:** implementa el filtrado, actualiza las instrucciones, personaliza el informe de `quality-checks`, crea un perfil de QA y añade las pruebas asociadas.

## Diferentes tipos de verificación

Has comprobado el código mediante pruebas automatizadas, inspección manual en el navegador y exploración del navegador con MCP. La habilidad `quality-checks` ejecutó las pruebas, el lint y las comprobaciones de tipos, y presentó los resultados en el formato nuevo. El agente de QA reunió esos resultados con la revisión de los requisitos y la cobertura de pruebas.

Antes de autorizar una combinación, revisa el código y las evidencias. Actualiza las pruebas o capturas afectadas después de realizar cambios.

## Buenas prácticas

El contexto y las herramientas que proporcionas a Copilot determinan su trabajo. En este taller has actualizado instrucciones, personalizado una habilidad, creado un perfil de QA y configurado MCP. Reutiliza estas personalizaciones y ajústalas a las necesidades del equipo:

- las instrucciones establecen estándares;
- las habilidades describen tareas repetibles;
- los agentes personalizados definen funciones especializadas;
- los servidores MCP conectan herramientas externas.

Adapta el **modo y el modelo** a la tarea. Usa **Plan** para pensar el enfoque, **Interactive** para mantener el control de cambios específicos y **Autopilot** para tareas bien delimitadas.

## Más por explorar

Algunas funciones adicionales del CLI son:

- `/review`, para pedir al agente de revisión de código que analice los cambios.
- `/rubber-duck`, para dialogar sobre un problema y obtener otra perspectiva.
- `/fleet`, para orquestar subtareas independientes en paralelo.
- `/worktree`, para aislar una tarea separada.
