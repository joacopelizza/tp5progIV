# Migrar Cafetería Origen a GraphQL

## Motivo

Las pantallas necesitan datos distintos y la API REST agregaba rutas y llamadas específicas. La consigna del TP final propone reemplazar la API de dominio por GraphQL, migrar el sitio y el panel, y conservar las correcciones de seguridad del TP4.

## Alcance

El change documenta el esquema GraphQL, sus resolvers y servicios, las operaciones del sitio y del panel, la cola de barra, las sesiones, los límites de seguridad y sus pruebas. La implementación actual monta GraphQL en `/graphql` y conserva estas rutas REST:

- `GET /api/salud`.
- `GET /api/csrf-token`.
- `POST /api/admin/imagenes`.

La consigna enumera salud e imágenes entre las rutas REST que se conservan, pero no menciona `/api/csrf-token`. README y AGENTS registran que esa diferencia requiere confirmación del grupo. No se considera resuelta en este change.

El cliente del proyecto usa POST para sus operaciones GraphQL y hay un test que rechaza mutaciones enviadas por GET. La aplicación monta el middleware GraphQL sin restringir el método en `src/app.ts`; no se encontró un test que demuestre que también se rechazan consultas GET. Por eso, este documento no afirma que GET esté bloqueado para toda operación.

## Especificaciones relacionadas

`specs/` contiene las especificaciones funcionales y las de las fallas GraphQL 25–32. Sus escenarios describen el comportamiento esperado y se contrastan con la cobertura actual en `tasks.md`. La presencia de una spec no demuestra que se haya aprobado antes de implementar. Los archivos de `specs/` no están versionados en el historial Git disponible, por lo que ese historial no prueba su fecha ni aprobación.

La privacidad de `Pedido.cliente` se documenta en el change relacionado `../proteger-cliente/` y su spec `../proteger-cliente/specs/pedido-cliente/spec.md`. Ese change no tiene `design.md` ni `tasks.md` en el árbol actual; su propuesta aún describe pruebas como trabajo a agregar, mientras el test ya está en el árbol de trabajo. Está vinculada al criterio CA-18 de la documentación actual. No se encontró una definición para CA-17 y no se le asigna un significado.

## Fuera de alcance

La carga de archivos permanece en la ruta REST de imágenes. La migración opcional del menú React del TP3 no forma parte de la entrega base.

## Límites de evidencia

La propuesta describe la migración y su estado documentado; no acredita por sí misma aprobaciones previas, revisiones de PR, resultados de ejecución ni ciclos TDD. `tasks.md` separa implementación, cobertura, resultados anotados y evidencias pendientes.
