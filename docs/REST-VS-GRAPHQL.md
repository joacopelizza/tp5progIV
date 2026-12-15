# REST y GraphQL

En el TP4, las operaciones de dominio se atendían con rutas REST. En el TP final, el sitio y el panel envían operaciones GraphQL mediante `POST /graphql`. La migración cambia cómo se piden los datos; las reglas de negocio siguen en los servicios del proyecto.

## Qué cambió

- **Datos de pedidos:** GraphQL permite seleccionar pedido, mesa e ítems en una operación. DataLoader agrupa consultas SQL repetidas: el test CA-10 cuenta dos consultas del adaptador SQL al cargar veinte pedidos con sus relaciones. Ese resultado no es una medición de solicitudes de red ni de tiempo de respuesta.
- **Caché HTTP:** REST podía aprovechar caché por URL para respuestas GET, según sus cabeceras. El cliente actual envía GraphQL por POST, así que no obtiene automáticamente esa caché por URL. No hay una medición de caché del TP4 y del TP final para afirmar una mejora o una pérdida observada.
- **Errores:** REST distinguía resultados con códigos HTTP. GraphQL comunica errores de dominio en `errors[].extensions.code`; un error de resolver puede llegar dentro de una respuesta HTTP 200. Los errores de validación HTTP y el límite de tamaño pueden usar un status no exitoso, por ejemplo HTTP 413 para un body demasiado grande.
- **Archivos:** la carga sigue por `POST /api/admin/imagenes`; no se envía el archivo mediante una operación GraphQL.

La implementación también monta `GET /api/salud` y `GET /api/csrf-token`. La consigna enumera la ruta de salud y la carga de imágenes entre las rutas REST conservadas, pero no menciona la ruta del token CSRF. El cliente actual la usa para la carga de imágenes; su compatibilidad con la consigna sigue pendiente de confirmar. README describe las rutas vigentes.

## Cantidad de solicitudes en la pantalla de pedidos

La cantidad de solicitudes de red antes y después de la migración sigue pendiente. No encontramos un HAR, una captura de DevTools ni otro registro de conteos; `openspec/changes/migrar-api-graphql/tasks.md` también deja la medición pendiente.

Para medirlo, el grupo debe cargar la misma pantalla y los mismos datos en ambas versiones, usando el mismo navegador y condiciones de caché. En Network, contar todas las solicitudes que forman parte de la carga de la pantalla, incluidas las auxiliares, y guardar la evidencia junto con fecha, navegador y condición de caché.

| Versión | Solicitudes de red | Fecha, navegador y condición de caché |
| --- | ---: | --- |
| TP4, pantalla de pedidos | Pendiente de medir | Pendiente |
| TP final, pantalla de pedidos | Pendiente de medir | Pendiente |

El conteo SQL de CA-10 es una comprobación de DataLoader y no reemplaza esta medición de solicitudes de red.

## Referencias

- README: instalación, esquema GraphQL, ejemplos y rutas actuales.
- `docs/VULNERABILIDADES.md`: inventario histórico de vulnerabilidades del TP4.
- `docs/SEGURIDAD-GRAPHQL.md`: controles y observaciones de las fallas GraphQL 25–32.
- `openspec/changes/migrar-api-graphql/tasks.md`: estado de pruebas y pendientes de entrega.
