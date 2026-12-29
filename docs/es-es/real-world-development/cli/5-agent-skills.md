---
title: "Lección 5 - Personalizar y utilizar una habilidad de comprobaciones de calidad"
description: "Explora la habilidad existente quality-checks, personaliza el formato del informe y úsala para validar el filtrado."
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

Escribir código no es suficiente: también hay que validarlo. Las pruebas, el lint y las comprobaciones de tipos son partes esenciales de integración continua. Las **habilidades de agente** permiten a Copilot comprender cómo ejecutar este tipo de tareas de forma reutilizable.

En esta lección:

- explorarás la habilidad `quality-checks` existente.
- personalizarás el formato de sus resultados.
- cargarás y ejecutarás la habilidad.

## Estructura de una habilidad

Una habilidad de agente agrupa instrucciones reutilizables, scripts ejecutables y recursos de apoyo. Su punto de entrada es un archivo `SKILL.md` con frontmatter `name` y `description`, seguido de las instrucciones de cuándo y cómo realizar la tarea.

Las habilidades pueden residir en `.github/skills` para compartirlas con el equipo o en `~/.copilot/skills`.

## Explora la habilidad

1. Abre `.github/skills/quality-checks/SKILL.md`.
2. Revisa `name` y `description`.
3. Lee las instrucciones de pruebas y lint.
4. Observa si ya existe una sección de formato de resultados.

## Personaliza el informe

Añade una sección que indique a Copilot cómo presentar los resultados de forma uniforme. Puedes pedir que el informe incluya el estado de cada comprobación, los errores encontrados y las correcciones aplicadas.

```plaintext
Update the quality-checks skill to format results as: check name, pass/fail, command, summary, and follow-up action. Keep the existing commands and lint behavior unchanged.
```

Recarga la habilidad y ejecútala en modo Interactivo. Si hay errores, pide al agente que los corrija y vuelve a ejecutar las comprobaciones hasta que estén limpias.

## Resumen y próximos pasos

Has personalizado una habilidad reutilizable y la has utilizado para ejecutar las comprobaciones del proyecto. A continuación, utilizarás Playwright MCP para validar la interfaz en un navegador real.

[previous-lesson]: ../4-custom-instructions/
[next-lesson]: ../6-mcp-playwright/
