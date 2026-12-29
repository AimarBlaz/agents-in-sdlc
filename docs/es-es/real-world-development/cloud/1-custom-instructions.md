---
title: "Ejercicio 1 - Instrucciones personalizadas (agente en la nube)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

El contexto es esencial al trabajar con IA generativa. Cuando una tarea debe realizarse de una forma concreta, debes facilitar esa orientación a Copilot. Los archivos de instrucciones permiten indicar qué se quiere conseguir y cómo debe hacerse.

En este ejercicio:

- explorarás las instrucciones globales del repositorio y las específicas por ruta;
- añadirás un estándar global a `.github/copilot-instructions.md`.

## Archivos de instrucciones

Tailspin Toys contiene directrices de desarrollo, entre ellas:

- la capa de datos requiere pruebas unitarias;
- la interfaz debe usar un tema oscuro y una apariencia moderna;
- el código debe incluir comentarios TSDoc;
- cada archivo debe comenzar con un bloque de comentarios que explique su propósito.

Los archivos de instrucciones permiten que Copilot tenga esta información al generar código.

## Añade un estándar

Crea una rama `custom-instructions-cloud` y abre `.github/copilot-instructions.md`. Debajo de los estándares existentes, añade:

```markdown
- Cada función exportada debe tener un comentario TSDoc que describa su propósito, sus parámetros y su valor de retorno.
- Antes de las importaciones o de cualquier código, añade un bloque de comentarios al archivo que explique su propósito.
```

Confirma, envía la rama y combina la solicitud de incorporación de cambios en `main`. El agente en la nube leerá estas instrucciones al trabajar desde esa rama.

> [!TIP]
> Las instrucciones pueden añadirse directamente a `main` para el taller, pero una rama refleja mejor el flujo habitual de un proyecto.

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-cloud-agent/
