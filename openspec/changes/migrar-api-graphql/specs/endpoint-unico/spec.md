# API GraphQL en un endpoint

## Requisito

La consigna dirige las operaciones de dominio a `/graphql` por POST y conserva `GET /api/salud` y `POST /api/admin/imagenes`. La aplicación también monta `GET /api/csrf-token`; su compatibilidad requiere confirmación del grupo. `src/app.ts` monta el middleware GraphQL para `/graphql` sin filtrar el método HTTP. El cliente usa POST y la cobertura actual rechaza mutaciones por GET; no se encontró prueba de rechazo de queries GET.

### CA-1
**Dado** el servidor iniciado, **cuando** llega una consulta GraphQL por POST, **entonces** se ejecuta contra el esquema; **cuando** se intenta una mutación por GET, **entonces** se rechaza.

## Contrato y errores

El SDL de producción está en `src/graphql/schema.graphql`. Los errores de parseo o validación se devuelven en `errors[]`; la mutación por GET se rechaza en la capa HTTP/GraphQL.

## Diseño y cobertura

Apollo Server se monta desde `src/app.ts`. Tests identificados: `tests/graphql.http.test.ts`, `tests/graphql.seguridad-http.test.ts` y `tests/graphql.rest.test.ts`. Este último prueba un conjunto de rutas REST de dominio con GET; no demuestra por sí solo que se hayan comprobado todos los métodos y rutas.

## Estado

- Implementación: middleware GraphQL y rutas citadas presentes en `src/app.ts`.
- Cobertura automatizada: POST, mutaciones GET y rutas seleccionadas.
- Pendiente: confirmar la ruta CSRF y definir si las queries GET deben rechazarse; no se presume esa decisión.
