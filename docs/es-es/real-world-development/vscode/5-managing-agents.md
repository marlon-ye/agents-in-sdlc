---
title: "Ejercicio 5 - Supervisar y gestionar agentes"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← Lección anterior: Agentes personalizados][previous-lesson] |
|:--|

Cuando usas el modo de agente de GitHub Copilot, trabaja de forma autónoma: explora el código, propone cambios, edita archivos y ejecuta comandos. Como trabaja en el equipo en tiempo real, Copilot Chat de VS Code muestra cada llamada a herramientas y cada edición a medida que se producen. Puedes revisar cada diff, aceptar o rechazar cambios y orientar la conversación con mensajes de seguimiento para refinar o ampliar el trabajo sin salir del editor.

En este ejercicio:

- supervisarás en tiempo real el trabajo del agente de accesibilidad.
- revisarás y aceptarás las ediciones propuestas.
- orientarás al agente durante la sesión para que añada un modo claro junto al modo de alto contraste.

## Escenario

El agente personalizado de accesibilidad del [ejercicio 4][previous-lesson] está implementando el modo de alto contraste. Mientras trabaja, el equipo de diseño solicita también un control para el modo claro, pensado para las personas a quienes les resulta demasiado oscuro el tema predeterminado. En vez de iniciar una conversación nueva, ampliarás el trabajo de la sesión existente.

## Supervisa el progreso de Copilot

La vista Copilot Chat muestra cada paso del agente: los archivos que explora, los comandos que ejecuta y las ediciones que propone. Cada edición aparece en el chat con un diff y los controles **Conservar** y **Deshacer**.

1. Vuelve a la vista Copilot Chat del ejercicio 4.
2. Mientras trabaja el agente, desplázate por el chat para ver cada llamada a herramientas: lecturas y ediciones de archivos y comandos del terminal que solicita ejecutar.
3. Cuando proponga una edición, el diff aparecerá en el chat:
   - selecciona **Conservar** para aceptar el cambio.
   - selecciona **Deshacer** para revertirlo y permitir que el agente vuelva a intentarlo.
4. También puedes abrir el indicador **Archivos modificados** de la parte superior del chat para ver todos los archivos modificados durante la sesión.

> [!NOTE]
> Si una llamada a una herramienta requiere permiso, por ejemplo, para ejecutar un comando del terminal, el agente se detendrá y mostrará una solicitud **Permitir**. Aprueba solo los comandos que consideres adecuados.

5. Espera a que el agente termine de implementar el modo de alto contraste. Deberías recibir un mensaje final que resuma los cambios.

## Pide al agente que añada el modo claro

Ahora que está implementado el modo de alto contraste, amplía la misma conversación para añadir un control del modo claro. Como continuarás en la misma sesión, el agente conserva el contexto del trabajo: los componentes modificados, el enfoque de estilos y el patrón de almacenamiento local.

1. Envía este mensaje de seguimiento en Copilot Chat:

    ```plaintext
    ¡Buen trabajo! Ahora añade un control del modo claro junto al control de alto contraste. El modo claro debe seguir el mismo patrón: guarda la preferencia en el almacenamiento local y permite acceder a él desde la misma zona de la interfaz. El usuario debe poder activar el modo claro y el modo de alto contraste de forma independiente.
    ```

2. El agente continuará desde donde lo dejó, explorará los cambios y propondrá las actualizaciones del modo claro.
3. Revisa cada edición nueva a medida que aparezca. Usa **Conservar** o **Deshacer** para cada diff.
4. Si el agente sigue un enfoque que no quieres —por ejemplo, intenta reorganizar el área de los controles de una forma que no te gusta—, detenlo con el botón **Detener** junto al campo de mensaje y envía una aclaración.

> [!TIP]
> Dirigir una sesión en curso es más rápido que empezar de nuevo. Envía mensajes de seguimiento para pedir ajustes («simplifica el CSS y usa variables CSS en lugar de duplicar selectores»), corregir el enfoque («no añadas un tercer control; integra el modo claro en el panel de configuración existente») o ampliar el alcance («añade también métodos abreviados de teclado para ambos controles»).

## Revisa los archivos modificados

Antes de confirmar el trabajo, revisa los archivos que ha modificado el agente.

1. Abre la vista **Control de código fuente** en VS Code.
2. Revisa la lista completa de archivos. Deberías ver cambios en los componentes Astro, los estilos y las pruebas relacionadas.
3. Abre algunos archivos y revisa los diffs. Confirma que se aplican los patrones de accesibilidad del agente personalizado: atributos ARIA, navegación con teclado, HTML semántico y persistencia en el almacenamiento local.
4. Cuando estés conforme, prepara y confirma los cambios desde el panel Control de código fuente. Los publicarás en [la siguiente lección][next-lesson].

## Resumen y próximos pasos

Has usado el modo de agente de Copilot Chat para supervisar y dirigir una sesión en curso: has revisado cada edición, aceptado o rechazado cambios y enviado mensajes de seguimiento para ampliar el trabajo sin perder contexto.

En esta lección has explorado:

- cómo supervisar el trabajo de un agente en tiempo real.
- cómo aceptar y rechazar ediciones individuales.
- cómo dirigir una sesión en curso con mensajes de seguimiento.

En la [siguiente lección][next-lesson], publicarás tu trabajo de accesibilidad en una solicitud de incorporación de cambios y revisarás los resultados del agente personalizado local.

## Recursos

- [Copilot Chat en VS Code][copilot-chat-vscode]
- [Usar el modo de agente][agent-mode]

---

| [← Lección anterior: Agentes personalizados][previous-lesson] | [Siguiente lección: Iterar sobre el trabajo de Copilot →][next-lesson] |
|:--|--:|

[previous-lesson]: ../4-custom-agents/
[next-lesson]: ../6-iterating/
[copilot-chat-vscode]: https://code.visualstudio.com/docs/copilot/chat/copilot-chat
[agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
