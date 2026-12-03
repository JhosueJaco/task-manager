# Diseño técnico: Reabrir tareas

## Arquitectura actual

- Lenguaje: Python.
- Framework: FastAPI.
- Interfaz de pruebas: Swagger UI.
- Almacenamiento: lista en memoria llamada `tasks`.
- Archivo principal: `main.py`.

## Implementación propuesta

Crear el endpoint PUT `/tasks/{task_id}/reopen` en `main.py`.

El endpoint buscará la tarea por su identificador.

- Si existe y está completada, cambiará `completed` a `False` y devolverá la tarea.
- Si ya está pendiente, conservará su estado y devolverá el mensaje "La tarea ya está pendiente".
- Si no existe, devolverá HTTP 404.

## Decisiones de diseño

### Responsabilidad única (SRP)
La función de reapertura tendrá la responsabilidad de cambiar el estado de una tarea.

### Bajo acoplamiento
La operación estará disponible mediante una ruta HTTP y podrá probarse desde Swagger UI sin depender de una interfaz adicional.

### DRY
Se utilizará la lista `tasks` existente y se evitará duplicar la lógica de almacenamiento.

### KISS
Se implementará una función sencilla dentro de `main.py`, manteniendo la arquitectura actual.

## Atributos de calidad

1. Mantenibilidad: conservar la estructura actual y agregar una función independiente.
2. Confiabilidad: verificar que una tarea inexistente produzca HTTP 404 y que una tarea pendiente no cambie de estado.

## Restricciones

- Mantener Python y FastAPI.
- No modificar los endpoints existentes.
- Conservar el almacenamiento en memoria.

## Ajuste realizado por el equipo

Se decidió especificar el formato de respuesta cuando la tarea ya está pendiente.

La API devolverá HTTP 200 con el estado de la tarea y el mensaje:
"La tarea ya está pendiente".

Justificación: esto permite que el cliente conozca el estado actual y entienda por qué no hubo cambios.
