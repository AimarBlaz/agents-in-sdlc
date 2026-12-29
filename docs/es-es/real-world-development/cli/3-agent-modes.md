---
title: "Lección 3 - Modos de agente: Plan y Piloto automático"
description: "Utiliza Plan para acordar un enfoque, Piloto automático para desarrollar el filtrado desde una incidencia y modo Interactivo para revisar el resultado."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Has añadido una pequeña función. Los cambios mayores requieren un proceso más sólido. GitHub Copilot CLI permite seguir el flujo de trabajo existente de una organización, garantizando que construyamos las cosas adecuadas de la manera adecuada.

En esta lección:

- iniciarás una conversación desde una incidencia de GitHub.
- definirás los requisitos en el modo Plan.
- implementarás la función con el modo Piloto automático.
- revisarás el código.
- validarás la función en un navegador reenviado.

## Escenario

El catálogo de Tailspin Toys está creciendo y los visitantes necesitan reducir los juegos por categoría y editor. La incidencia del backlog describe la función, pero detalles como la combinación de categorías requieren acuerdo antes de escribir código. Usarás el modo Plan para resolver esas decisiones y después autorizarás una implementación limitada con Piloto automático.

## Modos de conversación

El **modo de conversación** controla cuánta autonomía tiene el agente. Pulsa <kbd>Shift</kbd>+<kbd>Tab</kbd> para cambiar de modo:

- **Interactive**: tú y el agente trabajáis juntos y el agente espera tu información antes de continuar.
- **Plan**: el agente crea primero un plan y no puede editar archivos del proyecto.
- **Autopilot**: el agente trabaja de forma autónoma, escribe código, ejecuta pruebas y itera hasta completar la tarea.

## Comienza desde la incidencia

Vuelve a tu Codespace y asegúrate de que el repositorio y la terminal están preparados. Actualiza `main`, crea una rama para el trabajo de filtrado y inicia Copilot CLI. Abre la pestaña **Issues**, muestra todas las incidencias y añade a la petición la titulada **Allow users to filter games by category and publisher**.

```bash
git checkout main
git pull --ff-only
git checkout -b game-filters-cli
copilot --yolo
```

## Planifica la función de filtrado

1. Pulsa <kbd>Shift</kbd>+<kbd>Tab</kbd> para cambiar al modo Plan.
2. Solicita al agente que cree el plan:

```plaintext
Create a plan for implementing this feature.
```

Revisa el plan, amplía las decisiones y pide cualquier corrección necesaria antes de aprobarlo.

## Aprueba el modo Piloto automático

Selecciona **Accept plan and build on autopilot (recommended)**, confirma que el indicador muestra **Autopilot** y observa cómo Copilot genera código y ejecuta pruebas.

> [!NOTE]
> La aprobación puede iniciar la implementación de inmediato. Revisa primero el plan y resuelve las dependencias o conflictos de puertos antes de dar por válidas las comprobaciones.

## Revisa y verifica la implementación

Cambia al modo Interactivo, ejecuta `/diff`, compara el resultado con la incidencia y las decisiones del plan, y resuelve las comprobaciones fallidas. Después, inicia la aplicación y prueba el filtrado por categoría y editor, así como el restablecimiento y los resultados vacíos.

## Resumen y próximos pasos

Has usado distintos modos de conversación para desarrollar y revisar una función. A continuación, profundizarás en cómo generar código que siga las prácticas documentadas mediante instrucciones personalizadas.

[previous-lesson]: ../2-add-star-rating/
[next-lesson]: ../4-custom-instructions/
