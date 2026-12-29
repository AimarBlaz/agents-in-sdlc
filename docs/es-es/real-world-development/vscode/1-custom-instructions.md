---
title: "Ejercicio 1 - Instrucciones personalizadas"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

Las instrucciones personalizadas proporcionan a Copilot el contexto necesario para respetar el estilo y los requisitos del proyecto.

En este ejercicio:

- explorarás las instrucciones del repositorio y las instrucciones específicas por ruta;
- añadirás un estándar de documentación;
- comprobarás cómo influye en las propuestas de Copilot.

## Tipos de instrucciones

- `.github/copilot-instructions.md` contiene orientación global del proyecto.
- `.github/instructions/*.instructions.md` aplica reglas a rutas o tipos de archivo concretos mediante el campo `applyTo`.

Explora los archivos disponibles en el proyecto y revisa las convenciones de TypeScript, Astro, pruebas y acceso a datos.

## Añade un estándar

Añade las siguientes reglas a `.github/copilot-instructions.md`:

```markdown
- Cada función exportada debe tener un comentario TSDoc que describa su propósito, parámetros y valor de retorno.
- Antes de las importaciones o de cualquier código, añade un comentario que explique el propósito del archivo.
```

Comprueba que Copilot tenga acceso a estas reglas y pide al agente que las aplique al crear o actualizar código.

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-agent-mode/
