---
title: "Ejercicio 5: Iterar sobre el trabajo de GitHub Copilot"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## Revisa el trabajo

Revisa las solicitudes de incorporación de cambios generadas por el agente en la nube: documentación, juegos relacionados y funciones de accesibilidad. Comprueba el código, las pruebas y los cambios de estilo antes de habilitar las aprobaciones finales.

> [!NOTE]
> Copilot puede aparecer bloqueado por el firewall al trabajar con recursos externos. Esta limitación es esperada cuando el acceso está restringido.

## Revisa la documentación

Abre la solicitud relacionada con la documentación y revisa:

- comentarios TSDoc;
- convenciones de TypeScript;
- encabezados de archivo;
- pruebas y comprobaciones del proyecto.

Pide cambios mediante comentarios o comentarios en líneas concretas. Puedes etiquetar `@copilot` y solicitar modificaciones como:

- añadir encabezados a los archivos;
- añadir documentación TSDoc;
- crear un README con la estructura de la aplicación Astro.

## Revisa los juegos relacionados

Abre la solicitud de la función de juegos relacionados y confirma que devuelve elementos de la misma categoría, excluye el juego actual y muestra un estado vacío cuando no hay coincidencias.

## Revisa la accesibilidad

Comprueba los modos de alto contraste y claro, el almacenamiento local, los atributos ARIA, la navegación con teclado y los cambios de CSS. Confirma que el comportamiento persiste después de recargar la página.

## Itera y combina

Solicita mejoras cuando sea necesario, espera las comprobaciones y convierte la solicitud de borrador a lista para revisión antes de combinarla.

[previous-lesson]: ../4-managing-agents/
