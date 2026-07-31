# Ejemplo: requisitos

## Funcionales

| Código | Requisito | Prioridad | Criterio de aceptación |
|---|---|---|---|
| RF-01 | Registrar solicitantes | Alta | El registro aparece en el listado |
| RF-02 | Registrar equipos | Alta | El equipo queda asociado a una ubicación |
| RF-03 | Crear solicitud | Alta | Guarda fecha, descripción, prioridad y equipo |
| RF-04 | Consultar solicitudes | Alta | Lista solicitudes con estado y responsable |
| RF-05 | Editar solicitud | Alta | Permite modificar prioridad y descripción |
| RF-06 | Cambiar estado | Alta | Permite pasar de pendiente a en proceso o cerrada |
| RF-07 | Filtrar por estado | Media | Muestra solo solicitudes del estado elegido |

## No funcionales

| Código | Requisito | Verificación |
|---|---|---|
| RNF-01 | Ejecución local | Se inicia en el computador del equipo |
| RNF-02 | Validación | No permite campos obligatorios vacíos |
| RNF-03 | Persistencia | Los datos permanecen al reiniciar |
| RNF-04 | Integridad | No permite solicitudes con equipo inexistente |
| RNF-05 | Documentación | README permite instalar y ejecutar |
