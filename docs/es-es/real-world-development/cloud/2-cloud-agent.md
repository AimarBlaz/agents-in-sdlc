---
title: "Ejercicio 2 - Agente de GitHub Copilot en la nube"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

El agente de GitHub Copilot en la nube puede realizar tareas de forma autónoma y asincrónica. Cuando termina, genera una solicitud de incorporación de cambios en borrador para que un desarrollador revise el resultado.

## Escenarios

Tailspin Toys tiene deuda técnica y trabajo de producto pendiente. Por un lado, necesita documentación TSDoc para las funciones exportadas. Por otro, el equipo de diseño quiere mostrar juegos relacionados en la página de detalles para permitir pruebas de aceptación de la experiencia de usuario.

Ambas tareas son apropiadas para asignarlas al agente en la nube y seguir trabajando mientras se ejecutan.

## Asigna una incidencia

1. Abre el repositorio en GitHub.
2. Selecciona **Issues** y después **New issue**.
3. Crea una incidencia titulada `Code lacks documentation`.
4. Describe que las funciones y métodos deben incluir comentarios TSDoc donde aclaren el comportamiento.
5. Selecciona **Assign to Copilot**.
6. Observa la solicitud de incorporación de cambios que el agente genera y revisa su sesión.

## Configura el entorno

El agente utiliza GitHub Actions. El flujo de trabajo `.github/workflows/copilot-setup-steps.yml` puede preparar Node.js, las dependencias, Playwright y la base de datos SQLite antes de que Copilot comience.

## Añade la función de juegos relacionados

Crea una segunda incidencia titulada `Show related games on the game details page`. Describe que debe:

- devolver desde `src/lib/` otros juegos de la misma categoría;
- excluir el juego actual;
- mostrar una sección «Related games» en la página de detalles;
- manejar el caso sin juegos relacionados;
- incluir pruebas unitarias;
- pasar todas las pruebas antes de crear la solicitud de incorporación de cambios.

Asigna la incidencia a Copilot y continúa con la revisión y las siguientes tareas mientras el agente trabaja.

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
