# Ejemplo: modelo de datos

## Entidades

### solicitante

- id_solicitante
- nombre
- correo
- tipo_usuario

### equipo

- id_equipo
- codigo_interno
- tipo
- ubicacion

### responsable

- id_responsable
- nombre
- especialidad

### solicitud

- id_solicitud
- fecha
- descripcion
- prioridad
- estado
- id_solicitante
- id_equipo
- id_responsable

## Relaciones

- Un solicitante puede crear muchas solicitudes.
- Un equipo puede aparecer en muchas solicitudes.
- Un responsable puede atender muchas solicitudes.
- Cada solicitud corresponde a un solicitante y un equipo.

## Restricciones

- La prioridad solo admite valores definidos.
- El estado inicia como `Pendiente`.
- No puede existir una solicitud sin solicitante.
- No puede existir una solicitud sin equipo.
