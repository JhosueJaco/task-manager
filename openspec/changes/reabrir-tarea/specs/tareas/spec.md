# Especificación de tareas

## ADDED Requirements

### Requirement: Reabrir una tarea completada

La API MUST permitir cambiar una tarea completada al estado pendiente.

#### Scenario: Reabrir una tarea completada

- WHEN se solicita reabrir una tarea que está completada
- THEN la API MUST devolver HTTP 200 y el campo `completed` debe ser `false`.

#### Scenario: Reabrir una tarea que ya está pendiente

- WHEN se solicita reabrir una tarea que ya está pendiente
- THEN la API MUST devolver HTTP 200, conservar `completed` en `false` e incluir el mensaje "La tarea ya está pendiente".

#### Scenario: Reabrir una tarea inexistente

- WHEN se solicita reabrir una tarea cuyo identificador no existe
- THEN la API MUST devolver HTTP 404.

#### Scenario: Reabrir una tarea que ya está pendiente

- WHEN se solicita reabrir una tarea que ya está pendiente
- THEN la API MUST devolver HTTP 200, conservar `completed` en `false` e incluir el mensaje "La tarea ya está pendiente".