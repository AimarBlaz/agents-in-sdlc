---
title: "Lección 9 - Comandos rápidos en GitHub Copilot CLI"
description: "Explora comandos rápidos para gestionar el contexto, seleccionar modelos, compartir sesiones y delegar opcionalmente a la nube."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

GitHub Copilot CLI incluye muchos comandos rápidos para interactuar con él. Estos comandos muestran información avanzada, permiten configurar el entorno y exponen funciones adicionales. Ya has utilizado `/diff`, `/mcp`, `/skills`, `/agent` y `/pr`; ahora explorarás otros útiles.

En esta lección:

- utilizarás `/context` y `/compact` para gestionar el contexto de la conversación.
- utilizarás `/model` para consultar los modelos disponibles.
- aprenderás cómo `/share` puede exportar o compartir una sesión.
- explorarás opciones para trabajo paralelo, worktrees y delegación al agente en la nube.

## Explora el contexto de Copilot CLI

En tareas grandes o complejas puedes alcanzar el límite de contexto del modelo. Copilot CLI comprime automáticamente la conversación cuando hace falta y también puedes inspeccionarla o compactarla tú mismo.

1. Vuelve a tu Codespace y inicia Copilot CLI desde la raíz del repositorio.
2. Introduce `/context` y revisa el modelo, el uso de tokens y la distribución del contexto.
3. Introduce `/compact` para comprimir la conversación.
4. Introduce `/context` de nuevo y compara el resultado.

## Selecciona un modelo y comparte una sesión

Utiliza `/model` para ver y seleccionar los modelos disponibles. Elige un modelo más rápido para tareas rutinarias y uno más capaz para trabajo complejo. Utiliza `/share` para exportar o compartir la conversación según la opción disponible en tu instalación.

## Trabajo paralelo y delegación

Los worktrees permiten aislar tareas independientes, mientras que otras opciones pueden delegar trabajo al agente en la nube. No delegues ni combinas cambios hasta revisar el alcance, las diferencias y las comprobaciones.

[previous-lesson]: ../8-create-pull-request/
[next-lesson]: ../10-review/
