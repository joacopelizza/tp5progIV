# Cargas agrupadas con DataLoader

## Requisito

Consultar veinte pedidos con sus relaciones no debe ejecutar una consulta SQL por cada ítem o producto.

### CA-10
**Dado** veinte pedidos con relaciones, **cuando** se resuelven en una operación, **entonces** DataLoader agrupa las consultas y el test cuenta las llamadas al adaptador.

## SDL y errores

Relaciones: `Pedido.items`, `ItemPedido.producto` y `Pedido.mesa`; sus tipos están en `src/graphql/schema.graphql`.

## Diseño y cobertura

Los loaders por petición están en `src/graphql/loaders.ts`. `tests/graphql.n-plus-1.test.ts` comprueba dos llamadas agrupadas usando un adaptador SQL simulado; no es integración con PostgreSQL real.

## Estado

Implementación y cobertura automatizada con adaptador simulado presentes. Falta cobertura equivalente con la base de integración.
