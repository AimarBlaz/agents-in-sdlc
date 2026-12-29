---
title: "Lección 6 - Validar la funcionalidad con Playwright MCP"
description: "Inspecciona o configura Playwright MCP en Copilot CLI y úsalo para explorar la función de filtrado en un navegador."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Además de escribir código, hay que trabajar con datos, servicios externos y automatizaciones. Los servidores MCP permiten a Copilot ampliar las capacidades incluidas en CLI con herramientas y servicios adicionales.

En esta lección:

- comprenderás qué es Model Context Protocol (MCP) y cómo lo utiliza Copilot CLI.
- añadirás el servidor MCP de Playwright si no está disponible.
- pedirás al agente que controle un navegador y explore la función de filtrado.

## Qué es MCP

[Model Context Protocol (MCP)][mcp-blog-post] permite a los agentes de IA comunicarse con herramientas y servicios externos en tiempo real. Cada servidor MCP actúa como puente para acceder a recursos y realizar acciones.

Entre los servidores populares se encuentran:

- **[Servidor MCP de GitHub][github-mcp]**: ofrece acceso a las API para gestionar repositorios, incidencias y solicitudes de incorporación de cambios.
- **[Servidor MCP de Playwright][playwright-mcp-server]**: proporciona automatización del navegador.

> [!CAUTION]
> Trata los servidores MCP como cualquier otra dependencia: revisa su código fuente, verifica el editor y considera sus implicaciones de seguridad.

## Añade Playwright MCP

Inspecciona la configuración de MCP con `/mcp`. Si Playwright no aparece, crea o actualiza la configuración de tu entorno para agregar el servidor de Playwright. Reinicia Copilot CLI y confirma que las herramientas de navegador están disponibles.

Pide a Copilot que inicie la aplicación y utilice Playwright para comprobar:

- el filtrado por categoría;
- el filtrado por editor;
- las combinaciones acordadas;
- el restablecimiento;
- el comportamiento sin resultados.

Anota las evidencias visuales y funcionales y usa `/diff` para revisar cualquier cambio generado.

[mcp-blog-post]: https://github.blog/ai-and-ml/generative-ai/what-is-the-model-context-protocol/
[github-mcp]: https://github.com/github/github-mcp-server
[playwright-mcp-server]: https://github.com/microsoft/playwright-mcp
