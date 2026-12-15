# Estado, cobertura y entregables

Este archivo separa el código presente, la cobertura automatizada identificada, los resultados que quedaron anotados anteriormente y la evidencia pendiente. La existencia de código o de un test no demuestra que la ejecución actual haya pasado. Las specs de este change no están en el historial Git disponible y no prueban aprobación previa.

## Matriz de funcionalidades y cobertura

| Funcionalidad / criterio | Implementación y tests identificados | Estado de cobertura y límite de evidencia |
|---|---|---|
| Endpoint GraphQL, CA-1 | `src/app.ts`; `tests/graphql.http.test.ts`, `tests/graphql.rest.test.ts`, `tests/graphql.seguridad-http.test.ts` | Hay cobertura de POST, rutas REST heredadas seleccionadas y rechazo de mutaciones por GET. No se encontró prueba de rechazo de queries GET ni de todas las rutas REST por método. `/api/csrf-token` sigue requiriendo confirmación frente a la consigna. |
| Filtros de catálogo, CA-2 | `src/services/catalogo.service.ts`; `tests/graphql.catalogo.test.ts`, `tests/graphql.paginas.test.ts` | Hay tests de filtros, producto ausente y límites. No se registra aquí una ejecución actual. |
| Precio de dominio, CA-3 | `tests/graphql.catalogo.test.ts` usa `listarConConsulta` con un adaptador SQL simulado y verifica el valor 7360; otras pruebas de catálogo sustituyen servicios. | Cobertura del cálculo por la función de servicio con SQL simulado. No es prueba de integración con PostgreSQL real. |
| Crear pedido, CA-4 | `tests/graphql.pedidos-api.test.ts`, `tests/graphql.validacion.test.ts`; validación en resolver/servicio | Hay casos de creación, pedido sin mesa y producto inexistente. No se encontró un test explícito de mesa inexistente. Persistencia integrada en `npm test` queda pendiente. |
| Seguimiento, CA-5 | `tests/graphql.pedidos-api.test.ts`; privacidad adicional en `tests/graphql.campo-sensible.test.ts` | Hay caso anónimo y pedido inexistente. La visibilidad de `Pedido.cliente` se trata por separado en CA-18. |
| Permisos y transiciones, CA-6 | `tests/graphql.autorizacion.test.ts`, `tests/graphql.estados.test.ts`, `tests/graphql.pedidos-api.test.ts` | Hay cobertura automatizada de permisos y transición inválida. No se registra una ejecución actual en este archivo. |
| Reseñas, CA-7 | `tests/graphql.resenas-api.test.ts`, `tests/graphql.validacion.test.ts`, `tests/graphql.autorizacion.test.ts` | Hay cobertura de sesión, texto, validación y datos devueltos. Persistencia de reseñas en la suite sin Docker queda pendiente. |
| Sesión, CA-8 | `tests/graphql.login.test.ts`, `tests/graphql.sesion.test.ts`, `tests/graphql.seguridad-http.test.ts` | Hay cobertura de cookie, login, logout, `yo`, mensaje genérico y prevención CSRF de GraphQL. Ejecución actual no registrada aquí. |
| Administración, CA-9 | `tests/graphql.admin.test.ts`, `tests/graphql.autorizacion.test.ts` | Hay casos de consultas, cambio de rol, hosts, operaciones de producto y cambio de contraseña con servicios inyectados. No todas las mutaciones tienen un caso de error propio; las pruebas no dependen de PostgreSQL real. |
| DataLoader, CA-10 | `tests/graphql.n-plus-1.test.ts` | El test cuenta dos llamadas al adaptador simulado al resolver veinte pedidos. Integración equivalente con base real pendiente. |
| Introspección y sugerencias, CA-11 | `tests/graphql.produccion.test.ts` | El test comprueba introspección rechazada y que un error de campo desconocido no sugiera `cambiarRol`. No acredita una observación manual de producción. |
| Límites de alias, profundidad y costo; login con alias, CA-12 | `tests/graphql.seguridad-http.test.ts`, `tests/graphql.login.test.ts` | Hay tests automatizados para estos controles y para permitir la consulta de cola bajo el presupuesto. Los números CA de los tests no sustituyen los números de falla 25–28. |
| Body, batching y límite de listas, CA-13 | `tests/graphql.seguridad-http.test.ts`, `tests/graphql.paginas.test.ts` | El test de body verifica HTTP 413; el de batching verifica status de error, no efectos laterales ni el formato exacto del cuerpo; el límite de lista verifica rechazo con `BAD_USER_INPUT`. |
| Autorización de `Mesa.pedidos`, CA-14 | `tests/graphql.campo-sensible.test.ts`, `tests/graphql.autorizacion.test.ts` | Hay un caso automatizado con usuario CLIENTE que recibe `FORBIDDEN`. La privacidad de `Pedido.cliente` es distinta. |
| Sitio y panel, CA-15 | `src/public/js/graphql.js` y los clientes del sitio/panel | La implementación centralizada está presente. No se identificó en el inventario revisado un test automatizado dedicado a todos los comportamientos de interfaz descritos por el CA. |
| Cola de barra, CA-16 | `tests/e2e/pedidos.spec.ts` contiene dos recorridos Playwright | `tasks.md` anterior anotaba que ambos pasaron en un Compose aislado. No se dispone aquí de salida original que identifique fecha y estado exacto del código; la spec pide repetirlos antes de entregar. |
| Privacidad de `Pedido.cliente`, CA-18 | `openspec/changes/proteger-cliente/specs/pedido-cliente/spec.md`; test en `tests/graphql.campo-sensible.test.ts` | El test cubre visitante, otro cliente, dueño y personal con rol MOZO. La spec también enumera ADMIN y BARISTA, que no aparecen probados por separado. La spec es retrospectiva y no prueba aprobación previa. CA-17 no está definido en la documentación disponible. El change relacionado carece de `design.md` y `tasks.md`; su `proposal.md` aún describe el test como pendiente, discrepancia por resolver fuera de esta lista de archivos. |

## Matriz de fallas GraphQL 25–32

Los números de esta tabla identifican las fallas de seguridad de la consigna. Algunos tests usan nombres CA-11, CA-12, CA-13 o CA-14; esos identificadores funcionales no son la numeración de las fallas.

| Falla | Control descrito en código | Test automatizado identificado | Evidencia manual |
|---|---|---|---|
| 25 — Introspección | Apollo desactiva introspección en producción. | `tests/graphql.produccion.test.ts` comprueba que introspección produzca error. | `docs/SEGURIDAD-GRAPHQL.md` relata una observación; no se encontraron capturas o exportación original. |
| 26 — Alias | Validador limita alias; el resolver de login cuenta cada ejecución. | `tests/graphql.seguridad-http.test.ts` rechaza más de diez alias; `tests/graphql.login.test.ts` prueba intentos de login con alias. | Solo consta el relato en `docs/SEGURIDAD-GRAPHQL.md`; evidencia primaria pendiente. |
| 27 — Profundidad | Validador limita la profundidad a seis niveles y formatea el exceso como `TOO_MANY_REQUESTS`. | `tests/graphql.seguridad-http.test.ts` comprueba rechazo y código. | Solo consta el relato en `docs/SEGURIDAD-GRAPHQL.md`; evidencia primaria pendiente. |
| 28 — Costo | Validador limita campos y costo ponderado; los límites de lista se aplican aparte. | `tests/graphql.seguridad-http.test.ts` prueba costo, consulta de cola y límite de lista; `tests/graphql.paginas.test.ts` prueba límites SQL. | Solo consta el relato en `docs/SEGURIDAD-GRAPHQL.md`; evidencia primaria pendiente. |
| 29 — Batching HTTP | El endpoint devuelve error ante un arreglo de operaciones, según la prueba actual. | `tests/graphql.seguridad-http.test.ts` comprueba status de error. No prueba efectos laterales ni formato del cuerpo. | Solo consta el relato en `docs/SEGURIDAD-GRAPHQL.md`; evidencia primaria pendiente. |
| 30 — Autorización por campo | `Mesa.pedidos` exige autorización de personal. | `tests/graphql.campo-sensible.test.ts` comprueba que un usuario CLIENTE recibe `FORBIDDEN`. `Pedido.cliente` se prueba aparte. | Solo consta el relato en `docs/SEGURIDAD-GRAPHQL.md`; se describe como observación manual, sin artefacto primario localizado. |
| 31 — Sugerencias | Producción oculta sugerencias y detalles de esquema. | `tests/graphql.produccion.test.ts` comprueba que el error no sugiera `cambiarRol`. | Solo consta el relato en `docs/SEGURIDAD-GRAPHQL.md`; evidencia primaria pendiente. |
| 32 — Tamaño del body | Express limita el body GraphQL a 100 KB. | `tests/graphql.seguridad-http.test.ts` comprueba HTTP 413. No verifica el cuerpo de respuesta ni el tamaño exacto del límite efectivo. | Solo consta el relato en `docs/SEGURIDAD-GRAPHQL.md`; evidencia primaria pendiente. |

## Seguridad heredada del TP4

| Requisito | Evidencia disponible | Estado de trazabilidad |
|---|---|---|
| Mantener las 24 correcciones de seguridad del TP4 | La consigna lo exige. El proyecto conserva documentación histórica en `docs/VULNERABILIDADES.md`; existen pruebas GraphQL y el script `npm run check:security`. | No se encontró una matriz verificable que relacione cada una de las 24 correcciones con los controles y tests actuales. No se asigna aquí ninguna correspondencia. La trazabilidad individual queda pendiente. |

## Entrega y cuestiones pendientes

- Identificar qué tests REST heredados siguen aplicando y migrarlos o justificar su descarte. `npm run test:todo` incluye tests REST de nivel superior; no son por sí solos cobertura de las rutas de dominio actuales.
- Resolver con el grupo la compatibilidad de `GET /api/csrf-token` con la consigna y definir si se debe rechazar también GET para queries GraphQL.
- Completar persistencia de pedidos y reseñas dentro de `npm test` con la infraestructura exigida.
- Repetir los dos E2E antes de entregar y conservar el resultado de esa ejecución.
- Incorporar las exportaciones auténticas de tres sesiones, el enlace al video y evidencia de las revisiones por PR indicadas por la consigna.
- Completar la matriz de seguridad heredada TP4 solo con evidencia verificable.
- Resolver la diferencia con la consigna: el proyecto usa `node:test`; la consigna pide Vitest para pruebas unitarias y de resolvers.
- Completar las mediciones de solicitudes con DevTools en `docs/REST-VS-GRAPHQL.md`.
- Mantener explícito que las specs actuales no demuestran aprobación previa. Las carpetas `specs/` no están rastreadas en el historial Git disponible.

## Resultados de ejecución anotados anteriormente

Una versión previa de este archivo registraba estos resultados: `npm test` 59 aprobadas; `npm run test:seguridad` 37 aprobadas; `npm run check:security` 37 controles; `npm run test:e2e` 2 recorridos; además de `npm run codegen` y `npm run typecheck` aprobados. No se conservaron en este change las salidas originales, las fechas ni el commit exacto del código probado. Se mantienen como resultados históricos declarados en la documentación, no como verificación del estado actual.

## Historial TDD disponible

El historial contiene secuencias etiquetadas para algunos cambios. Para login existen `aa09dda` (spec en el registro de tareas), `3d5e685` (test, rojo en el mensaje) y `8cdf81a` (implementación, verde en el mensaje). Para costo por listas existen `63341d7` (spec), `ba54841` (test) y `8364a27` (implementación). Estos commits respaldan el orden y las etiquetas de los cambios, pero no incluyen por sí solos las salidas que prueben la ejecución roja, la ejecución verde o una aprobación previa de la spec. No todas las funcionalidades tienen una secuencia trazable completa.
