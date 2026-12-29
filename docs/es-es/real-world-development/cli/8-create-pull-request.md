---
title: "Lección 8 - Crear y combinar la solicitud de incorporación de cambios"
description: "Revisa el filtrado, las instrucciones, la actualización de la habilidad, el perfil de QA y las pruebas, y después crea una solicitud de incorporación de cambios y utiliza Agent Merge."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

La implementación del filtrado, las actualizaciones de instrucciones, la habilidad, el perfil de control de calidad y las pruebas están guardadas en una rama. Es el momento de revisarlos conjuntamente y abrir una solicitud de incorporación de cambios. Esta vez permitirás que **Agent Merge** gestione el proceso.

En esta lección:

- comprenderás qué es Agent Merge y cómo automatiza el ciclo de combinación.
- inspeccionarás el cambio completo y las evidencias de verificación.
- crearás la solicitud de incorporación de cambios del filtrado.
- habilitarás Agent Merge solo después de la revisión y confirmarás la combinación.

## Introducción a Agent Merge

Agent Merge automatiza el trabajo restante necesario para incorporar una solicitud de cambios. Puede corregir comprobaciones fallidas de integración continua, responder a comentarios de revisión y realizar rebase cuando sea necesario, y después habilitar la combinación automática si el repositorio lo permite.

Revisa el trabajo y decide si está listo antes de habilitar Agent Merge.

## Utiliza Agent Merge

1. Vuelve a tu Codespace.
2. Abre el diálogo de agente mediante `/agent`.
3. Selecciona **Default** y pulsa <kbd>Enter</kbd>.
4. Crea una solicitud de incorporación de cambios con `/pr create`.
5. Activa Agent Merge con `/pr agentmerge`.
6. Copilot supervisará la integración continua y combinará la solicitud una vez que todas las comprobaciones tengan éxito.

No autorices la combinación hasta haber revisado el diff, las comprobaciones y las evidencias del navegador.

[previous-lesson]: ../7-qa-agent/
[next-lesson]: ../9-cli-power-tools/
