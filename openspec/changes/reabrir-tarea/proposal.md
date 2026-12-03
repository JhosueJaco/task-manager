# Propuesta: Reabrir tareas

## Problema

Actualmente, la API permite crear tareas, listarlas y marcarlas como completadas, pero no permite volver a abrir una tarea completada.

## Solución propuesta

Agregar un endpoint PUT `/tasks/{task_id}/reopen` que permita cambiar el estado de una tarea completada a pendiente.

## Alcance

- Permitir reabrir tareas completadas.
- Mantener las tareas pendientes sin cambios.
- Informar cuando una tarea ya está pendiente.
- Devolver HTTP 404 cuando la tarea no exista.

## Beneficios

La funcionalidad permitirá administrar nuevamente las tareas sin necesidad de eliminarlas y crearlas otra vez.
