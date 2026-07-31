# Guía simple de Git y GitHub para el proyecto

## Objetivo

Utilizar GitHub para organizar tareas, registrar avances y combinar el trabajo del equipo sin perder archivos.

## Flujo recomendado

1. Crear un issue.
2. Asignar responsable.
3. Crear una rama.
4. Realizar cambios.
5. Confirmar cambios con commits claros.
6. Subir la rama.
7. Crear pull request.
8. Revisar y probar.
9. Integrar a `main`.
10. Cerrar el issue.

## Nombres de ramas

```text
feature/registro-usuarios
feature/listado-solicitudes
fix/error-conexion-mysql
docs/manual-usuario
```

## Mensajes de commit

Buenos ejemplos:

```text
feat: agrega formulario de registro de usuarios
fix: corrige validación de correo
docs: actualiza instrucciones de instalación
test: incorpora casos de prueba del login
refactor: separa consultas SQL de la interfaz
```

Evitar:

```text
cambios
avance
prueba
listo
asdf
```

## Comandos básicos

```bash
git clone URL_DEL_REPOSITORIO
git status
git pull
git switch -c feature/nombre-tarea
git add .
git commit -m "feat: describe el cambio"
git push -u origin feature/nombre-tarea
```

## Antes de crear un pull request

- El proyecto compila o inicia.
- La función fue probada.
- No se incluyeron contraseñas.
- No se subieron archivos innecesarios.
- Se actualizó la documentación cuando corresponde.
- El pull request explica qué cambia y cómo probarlo.

## Revisión de pull requests

El revisor debe verificar:

- Que la tarea esté relacionada con un issue.
- Que el cambio funcione.
- Que no rompa funciones existentes.
- Que el código sea comprensible.
- Que no exponga datos privados.

## Resolución de conflictos

No intenten resolver conflictos importantes sin coordinarse. Primero:

1. Guardar el trabajo.
2. Avisar al equipo.
3. Identificar qué archivos cambiaron.
4. Resolver en conjunto.
5. Probar nuevamente.

## Archivos que no deben subirse

- Contraseñas.
- Claves privadas.
- Carpetas de compilación.
- Dependencias descargadas cuando pueden restaurarse.
- Bases de datos con datos reales.
- Archivos temporales del IDE.

Revisar `.gitignore` y adaptarlo a la tecnología utilizada.

## Evidencia individual

La contribución de cada integrante puede demostrarse mediante:

- Issues asignados.
- Pull requests.
- Commits asociados a una tarea.
- Revisión de cambios.
- Documentación.
- Presentación de una función.
