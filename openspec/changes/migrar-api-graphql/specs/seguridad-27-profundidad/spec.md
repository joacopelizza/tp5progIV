# Falla 27: consultas profundas

## Requisito y escenario

**Dado** una operación con más de seis niveles, **cuando** se valida, **entonces** se rechaza antes de ejecutar resolvers.

La falla 27 corresponde a seguridad; los nombres CA usados por los tests son identificadores funcionales distintos.

## Control y cobertura

`src/graphql/seguridad.ts` limita la profundidad. El error de exceso se formatea como `TOO_MANY_REQUESTS`. `tests/graphql.seguridad-http.test.ts` comprueba el rechazo y el código GraphQL.

## Estado de evidencia

La prueba automatizada está presente. La observación manual se describe en `docs/SEGURIDAD-GRAPHQL.md`, sin captura o exportación original localizada.
