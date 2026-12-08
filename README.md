# To-Do List App

Aplicación web móvil para gestionar tareas pendientes. Permite agregar, listar, completar y eliminar tareas, y ver el detalle de cada una.

## Funcionalidades

- **Inicio:** resumen de tareas pendientes y completadas, progreso y pendientes por tipo.
- **Agregar:** nueva tarea con título, descripción y tipo (Trabajo, Casa, Negocios).
- **Lista:** tareas pendientes con opción de marcarlas como completadas y de eliminarlas. Filtro para ver las completadas.
- **Detalle:** al tocar una tarea se muestran título, descripción, tipo, estado y fecha de creación.

## Tecnología

- HTML, CSS y JavaScript puro (sin dependencias ni compilación).
- Los datos se guardan en `localStorage` del navegador.
- Diseño adaptable a móvil, con modo claro y oscuro.

## Cómo probar la aplicación

**Opción 1: en línea (GitHub Pages)**
Abrir la URL publicada: `https://TU-USUARIO.github.io/NOMBRE-DEL-REPO/`

**Opción 2: local**
1. Clonar o descargar el repositorio.
2. Abrir el archivo `index.html` en cualquier navegador (en celular, en modo vertical).

## Flujo de prueba sugerido

1. En **Agregar**, escribir un título, una descripción y elegir un tipo. Pulsar *Guardar tarea*.
2. En **Lista**, verificar que la tarea aparece como pendiente.
3. Pulsar el círculo para marcarla como completada y revisar el filtro *Completadas*.
4. Tocar una tarea para ver su **Detalle**.
5. Eliminar una tarea (pulsar dos veces para confirmar).
6. Volver a **Inicio** y comprobar que los contadores se actualizaron.
