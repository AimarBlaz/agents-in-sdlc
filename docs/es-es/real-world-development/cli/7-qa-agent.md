---
title: "Lección 7 - Crear y utilizar un agente de control de calidad"
description: "Crea un agente personalizado de control de calidad que combine los requisitos de la incidencia, la habilidad quality-checks y Playwright MCP."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Has utilizado la habilidad `quality-checks` para ejecutar comprobaciones automatizadas y Playwright MCP para observar la experiencia de filtrado. Ahora reunirás estas capacidades en un agente personalizado con un proceso de control de calidad claramente definido.

En esta lección:

- explorarás cómo un agente personalizado utiliza instrucciones, habilidades y herramientas MCP.
- crearás e inspeccionarás un perfil reutilizable de control de calidad.
- seleccionarás el agente de QA y revisarás sus resultados frente a la incidencia de filtrado.

## Qué es un agente personalizado

Un agente personalizado es una versión especializada de Copilot definida en un perfil Markdown. El perfil describe su propósito, sus instrucciones y sus herramientas disponibles.

## Crea el perfil de QA

Pide al agente predeterminado que cree `.github/agents/qa.agent.md` con una función llamada QA. El perfil debe:

- comprobar la función frente a la incidencia y los requisitos acordados;
- seguir las instrucciones del repositorio;
- ejecutar la habilidad `quality-checks`;
- utilizar Playwright MCP para verificar el comportamiento;
- añadir pruebas cuando falte cobertura;
- informar de cada requisito como aprobado, fallido o bloqueado, con evidencias;
- pedir permiso antes de modificar el código de implementación;
- no confirmar cambios ni abrir solicitudes de incorporación de cambios.

Revisa el perfil antes de utilizarlo y selecciona QA cuando estés listo para ejecutar la revisión.

## Resumen y próximos pasos

Has creado un agente especializado que reúne requisitos, comprobaciones automatizadas y evidencias del navegador. A continuación, revisarás el resultado completo y abrirás la solicitud de incorporación de cambios.

[previous-lesson]: ../6-mcp-playwright/
[next-lesson]: ../8-create-pull-request/
