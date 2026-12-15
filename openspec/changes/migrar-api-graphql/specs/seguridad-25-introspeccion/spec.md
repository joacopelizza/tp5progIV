# Falla 25: introspección en producción

## Requisito y escenario

**Dado** `NODE_ENV=production`, **cuando** se solicita introspección, **entonces** la respuesta no entrega el esquema.

La falla 25 es la numeración de seguridad de la consigna; no equivale al CA que el test usa en su nombre.

## Control y cobertura

Apollo desactiva introspección en producción en `src/graphql/servidor.ts`. `tests/graphql.produccion.test.ts` comprueba que la consulta de introspección produzca errores. La autorización de operaciones administrativas es un control separado y no se da por probada por este test.

## Estado de evidencia

La prueba automatizada está presente. `docs/SEGURIDAD-GRAPHQL.md` relata una observación manual, pero no se encontraron captura ni exportación original que permitan verificarla independientemente.
