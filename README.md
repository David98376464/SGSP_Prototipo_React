# SGSP - Sistema de Gestión de Obras de Construcción

Mismo diseño del FRONTEDN_SGSP, pero con los datos guardados en variables y todo el CRUD separado en servicios.

## Cómo correrlo

    npm install
    npm run dev

## Usuarios de prueba

| Tipo          | Correo                    | Contraseña         |
|---------------|---------------------------|--------------------|
| Administrador | ADMINSGSP@gmail.com       | CLAVEADMIN123      |
| Supervisor    | SUPERVISORSGSP@gmail.com  | CLAVESUPERVISOR123 |
| Empleado      | EMPLEADOSGSP@gmail.com    | CLAVEEMPLEADO123   |

## Carpetas

- `src/Datos/datosIniciales.js`: datos con los que arranca el sistema (roles, estados y los 3 usuarios).
- `src/Servicios/almacenMemoria.js`: las variables (listas) donde se guarda todo y funciones de ayuda.
- `src/Servicios/servicio*.js`: todo el CRUD y las reglas. Las pantallas solo llaman estas funciones.
- `src/Contexto/appContext.jsx`: sesión del usuario y `refrescar()` para repintar después de un cambio.
- `src/Paginas`, `src/Layouts`, `src/Componentes`, `src/Rutas`: la parte visual.

## Cada proyecto es individual

Tareas, incidencias, materiales, herramientas y movimientos guardan `idProyecto` y su propio `numero`.
Por eso puede existir la tarea 1 en el proyecto 1 y la tarea 1 en el proyecto 2.
Para buscar uno se usa el par (idProyecto, numero), por ejemplo `actualizarTarea(idProyecto, numero, datos)`.

## Para conectar la base de datos

Solo se cambian las funciones de `src/Servicios`. Las pantallas siguen llamando las mismas funciones.
Los datos se reinician al refrescar la página (viven en variables).
