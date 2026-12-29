---
title: "Lección 2 - Añadir valoraciones con estrellas: una mejora rápida"
description: "Utiliza Copilot CLI para realizar un cambio pequeño en las tarjetas de juegos, revisarlo en un navegador reenviado y combinarlo como primera solicitud de incorporación de cambios."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Ahora que has instalado Copilot CLI y probado una conversación, puedes realizar el primer cambio en el proyecto. Será pequeño: los juegos ya tienen una valoración en los datos, pero las tarjetas de la página principal todavía no la muestran. Pedirás al agente que la muestre, revisarás el cambio y lo combinarás como tu primera solicitud de incorporación de cambios.

En esta lección:

- iniciarás una conversación centrada en una rama de función.
- pedirás al agente que realice un cambio pequeño.
- revisarás el cambio con `/diff`.
- ejecutarás la aplicación para comprobar el cambio en un navegador reenviado.
- abrirás y combinarás tu primera solicitud de incorporación de cambios.

## Escenario

Cada juego de Tailspin Toys tiene una valoración con estrellas que ya aparece en su página de detalles. Las tarjetas de la página principal solo muestran el título, la categoría, el editor y la descripción. Como ejercicio inicial, pedirás al agente que muestre la valoración existente en cada tarjeta.

## Inicia una conversación y solicita el cambio

1. Vuelve a tu Codespace y abre la terminal.
2. Inicia Copilot con `copilot --yolo`.
3. Inicia una sesión nueva con `/new` y pulsa <kbd>Enter</kbd>.
4. Pide el cambio con una petición similar a:

```plaintext
Show each game's starRating out of 5 in the game cards on the list page. If the rating is null, show "No rating yet". Keep the card layout as it is, add tests, and run the relevant checks.
```

## Revisa las diferencias

Todas las modificaciones generadas por IA deben revisarse antes de combinarse. Ejecuta `/diff` e inspecciona cada archivo modificado. Confirma que la tarjeta muestra la valoración numérica cuando existe y `No rating yet` cuando `starRating` es `null`. Comprueba también las pruebas y los resultados de las verificaciones.

> [!NOTE]
> Copilot, como todas las herramientas de IA generativa, es probabilístico y no determinista. El código exacto puede variar; revisa el comportamiento en lugar de esperar una implementación concreta.

## Comprueba los cambios

Pide a Copilot que inicie la aplicación y comprueba las tarjetas en el navegador reenviado por Codespaces. Confirma las valoraciones de cero a cinco y pide al agente que detenga el servidor.

## Abre y combina la solicitud de incorporación de cambios

Revisa los archivos modificados y las comprobaciones, crea la solicitud de incorporación de cambios con `/pr create`, combina los cambios y vuelve a la rama `main` con `git checkout main` y `git pull`.

## Resumen y próximos pasos

Has realizado tu primer cambio con GitHub Copilot CLI: iniciaste una conversación, dirigiste al agente, revisaste el resultado y combinaste una solicitud de incorporación de cambios. A continuación, puedes comenzar desde la incidencia de filtrado y utilizar los modos Plan y Piloto automático.

[previous-lesson]: ../1-install-copilot-cli/
[next-lesson]: ../3-agent-modes/
