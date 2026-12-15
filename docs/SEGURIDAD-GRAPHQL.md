# Seguridad de GraphQL

Este documento separa lo que está implementado en el código, lo que comprueban los tests y las observaciones manuales registradas para las fallas 25–32.

El registro actual describe observaciones locales realizadas el 10 de diciembre de 2026: las fallas 25 y 31 en `localhost:8082` con `NODE_ENV=production`, y las demás en `localhost:8081`. No encontramos las exportaciones originales de las sesiones ni capturas de las respuestas, así que esos detalles quedan registrados en la documentación pero no se pueden contrastar con sus respuestas originales.

`openspec/changes/migrar-api-graphql/tasks.md` registra históricamente 37 pruebas aprobadas con `npm run test:seguridad` y 37 controles estáticos aprobados con `npm run check:security`. Esos resultados no son ejecuciones realizadas al revisar este documento. Los tests automatizados usan `node:test` con `tsx`; la consigna pide Vitest para pruebas unitarias y de resolvers.

## 25. Introspección abierta en producción

**Problema:** la introspección permite consultar el esquema de GraphQL.

**Control implementado:** `src/graphql/servidor.ts` configura `introspection: false` en producción y desactiva la landing page de Apollo.

**Test automatizado:** `tests/graphql.produccion.test.ts` inicia el servidor con configuración de producción y comprueba que la consulta de `__schema` produzca errores. También verifica que un campo desconocido no sugiera `cambiarRol`. El test no comprueba un status HTTP.

**Observación manual registrada:** en `localhost:8082`, con `NODE_ENV=production`, la consulta de introspección no devolvió el esquema y respondió con un error de validación. Apollo diferencia `extensions.code: GRAPHQL_VALIDATION_FAILED` de `extensions.validationErrorCode: INTROSPECTION_DISABLED`.

## 26. Abuso de alias en login

**Problema:** varias ejecuciones de login con alias dentro de una operación podrían concentrar intentos en una sola solicitud.

**Control implementado:** `src/graphql/seguridad.ts` limita a diez los alias por operación. El resolver de login llama al limitador por cada ejecución de `login`.

**Tests automatizados:** `tests/graphql.seguridad-http.test.ts` comprueba que once alias sean rechazados. `tests/graphql.login.test.ts` verifica que alias de login cuenten intentos individualmente con un limitador simulado; `tests/graphql.limiter.test.ts` comprueba el límite y el vencimiento de la ventana.

**Observación manual registrada:** en `localhost:8081`, una operación con once alias fue rechazada. No hay una captura de la respuesta original adjunta.

## 27. Consultas profundas

**Problema:** una consulta con demasiados niveles de relaciones puede consumir recursos.

**Control implementado:** `src/graphql/seguridad.ts` limita la profundidad a seis niveles. Cuando se supera el límite, el validador asigna `extensions.code: TOO_MANY_REQUESTS`.

**Test automatizado:** `tests/graphql.seguridad-http.test.ts` envía una consulta anidada que supera el límite y comprueba que se rechace con `TOO_MANY_REQUESTS`. El test comprueba que el status sea de error, no un valor HTTP específico.

**Observación manual registrada:** la guía anota que una consulta de siete niveles se rechazó en `localhost:8081`. No hay una captura de la respuesta original adjunta.

## 28. Consultas costosas

**Problema:** una operación puede pedir muchos campos o multiplicar el costo mediante listas y relaciones.

**Controles implementados:**

- **Cantidad de campos:** `src/graphql/seguridad.ts` rechaza operaciones con más de 200 campos.
- **Costo ponderado:** la misma regla calcula un costo máximo de 12.000. Las listas tienen un peso según su límite y cada campo `items` se pondera como hasta 20 ítems.
- **Resultados de listas:** los resolvers validan un máximo de 50 resultados mediante `validarLimiteLista`. La regla GraphQL rechaza límites literales mayores a 50 y los servicios pasan el límite validado como parámetro SQL.
- **Ítems de pedidos:** `validarPedido` limita a 20 los ítems de cada pedido nuevo. Además, `src/graphql/loaders.ts` limita a 20 las filas de ítems cargadas por pedido.

**Tests automatizados:** `tests/graphql.seguridad-http.test.ts` comprueba el límite de campos, el costo de listas anidadas y que la consulta de la cola siga siendo válida. `tests/graphql.paginas.test.ts` comprueba límites y parámetros usados en las consultas SQL. Las validaciones de pedidos se ejercitan en los tests GraphQL de pedidos.

**Observación manual registrada:** la guía anota que una consulta con varias listas de pedidos superó el presupuesto en `localhost:8081`. No se adjunta el documento enviado ni la respuesta original.

## 29. Batching HTTP

**Problema:** un arreglo de operaciones en un solo POST podría concentrar trabajo en una solicitud.

**Control implementado:** Apollo rechaza el batching HTTP; la aplicación no lo habilita.

**Test automatizado:** `tests/graphql.seguridad-http.test.ts` envía un arreglo JSON y comprueba que se rechace con un status HTTP de error. Ese test no comprueba el código GraphQL de la respuesta ni efectos laterales.

**Observación manual registrada:** la guía describe una respuesta HTTP 400 con un mensaje genérico y `INTERNAL_SERVER_ERROR`, sin operaciones ejecutadas. La respuesta original no está adjunta, así que esos detalles no se pueden verificar de manera independiente.

## 30. Autorización de `Mesa.pedidos`

**Problema:** una consulta pública podría navegar por relaciones y llegar a información reservada al personal.

**Control implementado:** el resolver de `Mesa.pedidos` exige rol ADMIN, BARISTA o MOZO, además del control de permisos de `Query.pedidos`.

**Test automatizado:** `tests/graphql.campo-sensible.test.ts` comprueba que un usuario CLIENTE reciba `FORBIDDEN` al intentar consultar `Mesa.pedidos`. Ese caso no usa un visitante anónimo.

**Observación manual registrada:** la guía describe una consulta anónima `pedido { mesa { pedidos } }` que respondió HTTP 200 con `UNAUTHENTICATED` en `Mesa.pedidos` y datos parciales con `mesa: null`. Ese detalle pertenece al registro manual, no al resultado del test. Como no encontramos la respuesta original, no se puede verificar su status ni contenido exactos.

El mismo archivo de tests comprueba aparte la privacidad de `Pedido.cliente`: el campo se muestra al dueño o al personal ADMIN, BARISTA o MOZO; visitantes y otros clientes reciben `null`.

## 31. Sugerencias que revelan el esquema

**Problema:** los errores por campos desconocidos pueden sugerir nombres válidos del esquema.

**Control implementado:** Apollo usa `hideSchemaDetailsFromClientErrors` en producción.

**Test automatizado:** `tests/graphql.produccion.test.ts` consulta un campo mal escrito y comprueba que el mensaje no sugiera `cambiarRol` ni incluya “Quisiste decir”. El test ejecuta la operación con el servidor configurado para producción; no verifica un status HTTP.

**Observación manual registrada:** la guía anota que un campo inexistente no reveló nombres válidos en `localhost:8082`. No hay una captura de la respuesta original adjunta.

## 32. Tamaño del body GraphQL

**Problema:** un body demasiado grande puede consumir memoria y trabajo de análisis antes de ejecutar la operación.

**Control implementado:** `src/app.ts` limita el parser JSON de `/graphql` a 100 KB. Cuando el límite se supera, responde HTTP 413 con `BAD_USER_INPUT` antes de llegar a Apollo.

**Test automatizado:** `tests/graphql.seguridad-http.test.ts` envía un documento mayor a 100 KB y comprueba HTTP 413. El test no comprueba el código de la respuesta ni el tamaño exacto del body.

**Observación manual registrada:** la guía anota un body de 103.058 bytes rechazado con HTTP 413. La solicitud y la respuesta originales no están adjuntas.

## Referencias

- README: esquema, ejemplos, instalación y rutas de la aplicación.
- `docs/VULNERABILIDADES.md`: problemas del punto de partida del TP4, sin tratarlos como fallas actuales.
- `openspec/changes/migrar-api-graphql/tasks.md`: estado histórico de las pruebas y tareas pendientes.
- `AGENTS.md`: reglas de seguridad, pruebas y tratamiento de evidencia.
