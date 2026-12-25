# De regreso al Indio — plano del predio

Plano interactivo del Parque Boronat para el domingo 18/10.

- Activá **Mover cosas** y arrastrá los sectores. Tocá un sector para cargar notas, responsable y emprendedores.
- Pestaña **Roles**: arrastrá cada nombre hasta su rol (con mouse o con el dedo), o tocá el nombre y después el rol. Soltarlo en «Personas» lo saca del rol.
- Pestaña **Tareas**: cosas para llevar y para no olvidarse, por grupo. Se arrastran nombres igual que en Roles, se tildan cuando están listas y se filtran por persona («De todos» → elegí un nombre) para ver qué tiene que hacer o llevar cada uno.
- Hoy la planilla está desconectada (el evento ya pasó): la página muestra `datos.js` y los cambios quedan en cada navegador.
- Con la planilla conectada, todos ven lo mismo: lo que se cambia en la página va a la planilla, y lo que se edita en la planilla aparece en la página en unos 10 segundos.

## Editar en la planilla

- Cada pestaña es una lista; la columna `id` identifica cada fila. No la cambies en filas que ya existen. Una fila nueva sin `id` recibe uno sola.
- `roles`: la columna `personas` va separada por comas (`Fran, Guille`). `orden` define el orden en la página.
- `emprendedores`: `sector` es el `id` del sector (`puestos-mesa`, `puestos-gazebo`); `estado` es consultado / pendiente / confirmado.
- `tareas`: `grupo` (Cosas a llevar, Feriantes, Durante el evento…), `tarea`, `detalle`, `personas` (separadas por comas) y `hecho` (tilde).
- `elementos`: la posición y la forma (`x`, `y`, `rot`, `pts`…) conviene moverlas desde la página.

## Sin planilla

Si `config.js` no tiene URL, o la planilla no responde al abrir la página, todo funciona como antes: arranca con `datos.js` y los cambios quedan en el navegador de cada uno (**Descargar datos** baja un `datos.js` para reemplazar el del repo; **Plano original** vuelve a lo que dice `datos.js`).

## Volver a conectar la planilla

1. En la planilla, **Extensiones → Apps Script**: pegar `apps-script/Codigo.gs`.
2. **Configuración del proyecto → Propiedades de la secuencia de comandos**: agregar `CLAVE` con una clave nueva. No va en el repo. Sin esa propiedad, la página puede leer pero no guardar.
3. **Implementar → Gestionar implementaciones**: archivar las viejas y crear una nueva.
4. Poner la URL nueva (termina en `/exec`) en `config.js`. La página pide la clave la primera vez que alguien guarda un cambio.

La columna `contacto` se guarda pero no se devuelve a la página: se ve solo en la planilla.

Archivos: `index.html` (la página), `datos.js` (plano, emprendedores, roles y personas de arranque), `config.js` (URL de la planilla), `sheets-db.js` (lee y escribe la planilla), `local-db.js` (guardado en el navegador), `apps-script/Codigo.gs` (el script de la planilla), `mapa.svg` (mapa base, calles y caminos de OpenStreetMap).
