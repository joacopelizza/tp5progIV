# Proteger el nombre del cliente en pedidos

## Problema

`pedido(id)` es pública y `Pedido.cliente` muestra el nombre guardado en el pedido. Esa combinación permite consultar nombres sin iniciar sesión.

## Cambio

El campo `Pedido.cliente` se muestra a su dueño y al personal autenticado (ADMIN, BARISTA o MOZO), porque el panel administrativo lo usa para listar pedidos. Para visitas y otros clientes devuelve `null`. El resto de la consulta pública de seguimiento no cambia.

## Verificación

Agregar pruebas del campo para visitante, cliente y personal. La prueba debe demostrar que el nombre se oculta y que el panel todavía puede recibirlo.
