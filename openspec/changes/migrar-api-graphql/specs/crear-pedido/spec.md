# Crear pedido

## Requisito

`crearPedido` acepta una mesa opcional y de 1 a 20 ítems; cada cantidad es un entero de 1 a 20. El servicio calcula el total y asigna el estado inicial `PENDIENTE`.

### CA-4
**Dado** un pedido válido, **cuando** se crea, **entonces** el servicio calcula el total y devuelve el estado `PENDIENTE`; una mesa o producto inexistente se informa como `BAD_USER_INPUT`.

## SDL y errores

`input NuevoPedidoInput { mesaId: Int items: [ItemPedidoInput!]! }`; `crearPedido(input: NuevoPedidoInput!): Pedido!`. Las entradas inválidas usan `BAD_USER_INPUT`.

## Diseño y cobertura

El resolver valida y delega en `src/services/pedidos.service.ts`. `tests/graphql.pedidos-api.test.ts` y `tests/graphql.validacion.test.ts` cubren creación, pedido sin mesa y producto inexistente. No se encontró un caso explícito para una mesa inexistente.

## Estado

La implementación y parte de la cobertura están presentes. Falta un test explícito de mesa inexistente y una prueba de persistencia con base de integración dentro de `npm test`; no se infiere que esos puntos estén completos.
