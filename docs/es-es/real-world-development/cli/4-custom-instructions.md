---
title: "Lección 4 - Guiar a Copilot con instrucciones personalizadas"
description: "Explora las instrucciones del repositorio, añade un estándar de documentación y aplícalo al código de filtrado."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

El contexto es esencial cuando se trabaja con IA generativa. Si una tarea debe realizarse de una forma concreta, esa orientación debe estar disponible para Copilot. Los archivos de instrucciones describen no solo qué código quieres, sino cómo debe estructurarse. Ahora que has creado el filtrado, explorarás las instrucciones utilizadas por Copilot, añadirás un estándar de documentación y lo aplicarás al código.

En esta lección:

- explorarás cómo llegan al agente las instrucciones del repositorio y las instrucciones específicas por ruta.
- actualizarás el archivo de instrucciones para asegurar que se siguen los estándares de código.
- comprobarás el impacto de los archivos de instrucciones en el código.

## Archivos de instrucciones

Las instrucciones personalizadas permiten proporcionar contexto y preferencias a Copilot para que comprenda mejor tu estilo de código y tus requisitos. Puedes crear instrucciones para todo el repositorio o para tipos de archivos concretos.

Hay dos tipos principales:

- `.github/copilot-instructions.md`, un único archivo enviado a Copilot para todas las solicitudes del repositorio.
- `.github/instructions/*.instructions.md`, archivos que proporcionan directrices para lenguajes, tipos de archivo o tareas concretas.

> [!NOTE]
> Otros formatos y niveles de compatibilidad varían según el entorno. Consulta la referencia de compatibilidad con instrucciones personalizadas antes de confiar en un formato concreto.

## Explora los archivos de instrucciones del proyecto

1. Vuelve a tu Codespace y abre `.github/copilot-instructions.md`.
2. Revisa la descripción del proyecto y las secciones de estándares de código.
3. Abre `.github/instructions` y explora las instrucciones disponibles para Astro, Drizzle, pruebas y otros tipos de archivo.

Tailspin Toys exige comentarios que expliquen decisiones no obvias, documentación TSDoc/JSDoc para funciones exportadas, contratos `Props` en componentes reutilizables de Astro y el mantenimiento de las directrices de formato y lint.

## Actualiza el estándar de documentación

Crea una rama `custom-instructions-cli`, abre `.github/copilot-instructions.md` y añade al archivo, debajo de los estándares existentes:

```markdown
- Cada función exportada debe tener un comentario TSDoc que describa su propósito, parámetros y valor de retorno.
- Antes de las importaciones o de cualquier código, añade un bloque de comentarios al archivo que explique su propósito.
```

Confirma el cambio y pide a Copilot que aplique el nuevo estándar al código generado para el filtrado. Revisa las diferencias y los resultados de las comprobaciones.

## Resumen y próximos pasos

Has explorado las instrucciones personalizadas y añadido un estándar de documentación a la configuración del proyecto. A continuación personalizarás una habilidad para ejecutar las comprobaciones de calidad.

[previous-lesson]: ../3-agent-modes/
[next-lesson]: ../5-agent-skills/
