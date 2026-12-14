---
title: "Lección 3 - Modos de agente: planificación y piloto automático"
description: "Explora los modos de agente: usa la planificación para acordar un enfoque, el piloto automático para crear el filtrado a partir de una incidencia y el modo interactivo para revisar y verificar el resultado."
authors:
  - geektrainer
lastUpdated: 2026-10-22
---

Hemos empezado con una pequeña funcionalidad para el proyecto. Sin embargo, los cambios mayores requieren un proceso más completo. La aplicación GitHub Copilot está diseñada para integrarse en el flujo de trabajo de una organización y ayudarnos a crear lo adecuado de la manera correcta. En esta lección comienza un proceso de desarrollo habitual con agentes: partirás de una incidencia para crear una funcionalidad, comprobarás que el código es válido y que la funcionalidad se comporta como se espera y, finalmente, la combinarás en el proyecto.

> [!NOTE]
> A medida que avances en el flujo de trabajo de la funcionalidad, usarás la misma sesión. Normalmente se usarían sesiones o PR diferentes para los distintos tipos de archivos, pero simplificaremos el proceso para centrarnos en los conceptos principales.

En esta lección:

- iniciarás una sesión de agente a partir de una incidencia de GitHub.
- definirás los requisitos en el modo **Planificación**.
- implementarás la funcionalidad en el modo **Piloto automático**.
- revisarás el código.
- validarás manualmente la funcionalidad en un canvas de navegador.

Mientras continúas con esta funcionalidad, actualizarás las instrucciones del repositorio, personalizarás la habilidad existente `quality-checks`, añadirás validación MCP, crearás un agente de QA y abrirás la PR de la funcionalidad.

## Escenario

El catálogo de Tailspin Toys crece y los visitantes necesitan filtrar los juegos por categoría y editor. La incidencia del backlog describe la funcionalidad, pero es necesario acordar algunos detalles antes de programar, como la combinación de categorías. Usarás el modo de planificación para decidir estos aspectos y, después, autorizarás una implementación acotada con el modo de piloto automático.

## Contexto

Incorporar agentes de programación con IA al flujo de desarrollo no cambia los fundamentos; de hecho, los hace aún más importantes. La mayoría de los desarrolladores siguen un flujo parecido a este:

1. Abrir una incidencia registrada con los detalles del trabajo necesario.
2. Planificar lo que se debe crear.
3. Crear y revisar el código.
4. Ejecutar las pruebas para validar el código.
5. Validar manualmente la nueva funcionalidad.
6. Crear una solicitud de incorporación de cambios (PR).
7. Combinar el código cuando se haya revisado y se haya completado correctamente la integración continua.

> [!NOTE]
> Los detalles exactos dependen del equipo y de la organización, pero la mayoría de los procesos siguen alguna variante de este enfoque.

Seguir este enfoque ayuda a que el código generado por IA cumpla los requisitos y pase por el mismo proceso de validación que el código escrito manualmente.

## Modos de sesión

El **modo de sesión** controla la autonomía del agente. Puedes seleccionarlo en el menú desplegable situado debajo del campo de mensaje y cambiarlo en cualquier momento:

- **Interactivo**: trabajas con el agente. Sugiere cambios y espera tus indicaciones antes de continuar.
- **Planificación**: el agente crea primero un plan. Lo revisas y apruebas antes de que el agente lo ejecute.
- **Piloto automático**: el agente trabaja de forma autónoma: escribe código, ejecuta pruebas e itera sin esperar indicaciones.

Empieza en el modo de planificación, revisa el plan y, después, usa el piloto automático para implementarlo.

## Inicia una sesión a partir de la incidencia

Confirma que la PR de valoraciones por estrellas se ha combinado y que tu `main` local está actualizado.

1. En la barra lateral, dentro de **Sesiones**, selecciona la carpeta del repositorio Tailspin Toys y, después, **Incidencias** en la navegación superior. Abre **Allow users to filter games by category and publisher**. Es una incidencia existente creada por la plantilla; no hace falta crear otra.
2. Selecciona **Nueva sesión** y elige un **árbol de trabajo nuevo** basado en `main` actualizado.

    ![Vista de la incidencia en la aplicación GitHub Copilot con una flecha que señala el botón Nueva sesión](../../../_images/app-new-session-from-issue.png)

3. Confirma que la incidencia está adjunta a la sesión y selecciona **Planificación** en el selector de modo.

> [!NOTE]
> Si no se encuentra Node.js o npm, pide al agente que ejecute `node --version` y `npm --version`. Si funcionan en el terminal, pero no en la sesión, revisa el `PATH` o la configuración del gestor de versiones de la aplicación y ciérrala por completo antes de volver a abrirla. Reintenta la operación y las comprobaciones; no reinstales npm solo porque el agente no lo encuentre.

## Planifica la funcionalidad de filtrado

La planificación te permite revisar el enfoque antes de que Copilot escriba código. Como has empezado desde la incidencia, Copilot ya tiene la solicitud como contexto. Envía:

```plaintext
Implementa esta funcionalidad.
```

Responde a las preguntas de Copilot y compara el plan con los criterios de aceptación de la incidencia. Comprueba que incluye filtros por categoría y editor, controles accesibles, cambios en el acceso a datos y pruebas. Aclara cualquier comportamiento dudoso, por ejemplo, cómo se combinan varias categorías o qué ocurre cuando no hay juegos que coincidan.

El plan debe incluir lint, pruebas unitarias, pruebas E2E y comprobaciones de tipos con las herramientas existentes del proyecto. Limítalo a implementar y probar el filtrado; crearás la PR después de completar el flujo de calidad. Pide cambios en el plan antes de aprobarlo y guarda el enlace de la incidencia y las aclaraciones acordadas para validarlos más adelante.

## Autoriza explícitamente el modo de piloto automático

Cuando estés conforme con el plan, selecciona **Aprobar e implementar este plan** o la opción equivalente de tu versión. Comprueba el modo activo: no des por supuesto que aprobar el plan cambia automáticamente el modo. El indicador debe mostrar **Piloto automático**.

Copilot empezará a implementar la funcionalidad. Observarás cómo sigue el plan, genera código y ejecuta pruebas de forma iterativa.

> [!NOTE]
> La aprobación puede iniciar la implementación inmediatamente, así que revisa primero el plan. Si Copilot informa de dependencias ausentes o de un conflicto de puertos, resuelve el problema de configuración antes de dar por completadas las comprobaciones. Detén solo los servidores que hayas iniciado tú.

## Revisa y verifica la implementación

Como cualquier otro código, el código generado se debe revisar antes de combinarlo. Revisa los cambios y ejecuta el sitio para confirmar que todo funciona.

1. Abre **Cambios** e inspecciona la implementación del filtrado y las pruebas.
2. Compara el resultado con la incidencia y las aclaraciones aprobadas, incluidas las combinaciones de categorías y editores. Confirma que los cambios siguen las instrucciones del repositorio.
3. Revisa los resultados de lint, las pruebas unitarias, las pruebas E2E y la comprobación de tipos. Una comprobación omitida no cuenta como superada.
4. Resuelve los errores y vuelve a ejecutar las comprobaciones afectadas antes de aceptar la implementación. La configuración E2E de Playwright compila y sirve una vista previa, y puede reutilizar un servidor local. Asegúrate de que el servidor probado pertenece a este worktree y no a una lección anterior.

## Explora la nueva funcionalidad

El código parece correcto, pero ¿se ejecuta? Pide a Copilot que inicie la aplicación y abra el sitio en un canvas de navegador.

1. Envía este mensaje:

    ```plaintext
    Inicia la aplicación y ábrela en el canvas del navegador.
    ```

2. En unos instantes, se iniciará la aplicación y se abrirá una ventana del navegador dentro de la aplicación Copilot.
3. Selecciona una categoría y confirma que los resultados coinciden. Borra el filtro, selecciona un editor y confirma que los resultados coinciden con él.
4. Combina filtros de categoría y editor y compara los resultados con la incidencia y el plan aprobado. Si se admiten varias categorías, verifica el comportamiento acordado.
5. Prueba una combinación sin juegos coincidentes y revisa el estado vacío. Borra o restablece los filtros y confirma que vuelve a aparecer la lista completa.
6. Cuando termines, pide a Copilot que detenga el servidor de desarrollo de esta sesión y cierre el canvas:

    ```plaintext
    Detén el servidor de desarrollo y cierra el canvas del navegador.
    ```

## Conserva esta sesión para las lecciones siguientes

Todavía no crees ni combines la PR de filtrado. Conserva esta sesión, el worktree y la rama para las lecciones 4 a 8. En la siguiente lección aplicarás instrucciones personalizadas al código de filtrado y después añadirás mejoras de calidad y de QA antes de crear y combinar la PR conjunta en la lección 8. Puedes dejar la sesión inactiva después de detener el servidor; vuelve a ella en la siguiente lección.

## Resumen y próximos pasos

Has usado distintos modos de agente para crear y revisar una funcionalidad. En esta lección:

- has iniciado una sesión de agente a partir de una incidencia de GitHub.
- has definido los requisitos en el modo **Planificación**.
- has implementado la funcionalidad en el modo **Piloto automático**.
- has revisado el código.
- has validado manualmente la funcionalidad en un canvas de navegador.

A continuación, profundizarás en la generación de código y en cómo respetar las prácticas documentadas mediante [instrucciones personalizadas][next-lesson].

## Recursos

- [Trabajar con sesiones de agente en la aplicación GitHub Copilot][agent-sessions]

[next-lesson]: ../4-custom-instructions/
[agent-sessions]: https://docs.github.com/copilot/how-tos/github-copilot-app/agent-sessions
