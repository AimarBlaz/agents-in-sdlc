---
title: "Ejercicio 3 - Agentes personalizados"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

Los agentes personalizados permiten crear asistentes especializados adaptados a tareas o ámbitos concretos. Se definen en archivos Markdown dentro de `.github/agents` y pueden reunir conocimientos, patrones y directrices reutilizables.

## Revisa el agente de accesibilidad

El proyecto incluye un agente personalizado para accesibilidad. Abre `.github/agents/accessibility.md` y revisa:

- su nombre y descripción;
- sus responsabilidades;
- sus prácticas recomendadas;
- sus ejemplos de HTML, CSS y JavaScript;
- sus errores comunes.

## Crea y asigna una incidencia

Crea una incidencia titulada `Add high contrast mode to website` con el siguiente objetivo:

```plaintext
We need a high contrast mode for the site. There should be a toggle for high contrast which the user can set. It should store the setting in local storage on the browser.
```

Asignala a Copilot y selecciona **Accessibility agent**. Copilot trabajará en segundo plano mientras revisas posteriormente su solicitud de incorporación de cambios.

[previous-lesson]: ../2-cloud-agent/
[next-lesson]: ../4-managing-agents/
