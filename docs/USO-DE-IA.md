# Uso de herramientas de IA

Esta bitácora reúne siete casos técnicos relacionados con cambios y pruebas del repositorio. No los presenta como siete interacciones con IA verificadas: los commits y tests permiten rastrear parte del trabajo técnico, pero no muestran por sí solos qué se pidió al agente ni qué respondió.

Las solicitudes y respuestas originales están pendientes de recuperar de las sesiones o de completar con información real del grupo. En el repositorio no está `docs/sesiones/` ni se encontraron las tres exportaciones que pide la consigna: una sesión de especificación, una de implementación con TDD y una de seguridad. Esta bitácora no reemplaza esas exportaciones y no puede considerarse completa para la consigna mientras falte esa evidencia.

## Casos técnicos rastreables

### Costo de consultas GraphQL — falla 28

- **Conversación original con IA:** No disponible. Los commits no permiten reconstruir el pedido ni atribuir una respuesta concreta al agente.
- **Cambio rastreable:** Se pondera el costo de las listas y se limita la cantidad de ítems. `63341d7` registra el ajuste de la especificación; `0e451d6` agrega una prueba para conservar la consulta de la cola de barra; `8364a27` implementa la ponderación y el límite de ítems.
- **Problema registrado:** El presupuesto inicial también rechazaba una consulta de la cola de barra.
- **Detección y corrección:** `tests/graphql.seguridad-http.test.ts` cubre operaciones de costo alto y comprueba que la consulta de la cola siga permitida. Los commits muestran el cambio de especificación, la prueba y el ajuste de implementación.
- **Revisión del grupo:** No se puede determinar a partir de esos commits. Completar con la sesión o información de quienes participaron.

### Alias en el login — falla 26

- **Conversación original con IA:** No disponible. No se puede afirmar qué solución propuso el agente.
- **Cambio rastreable:** `tests/graphql.login.test.ts` comprueba que cada ejecución de `login` con alias consume un intento. `f2eaa89` agrega una prueba para este caso.
- **Problema que se comprueba:** Una operación puede incluir varias ejecuciones del campo `login`; el control debe contabilizarlas individualmente.
- **Detección y corrección:** El test de alias comprueba el comportamiento del límite. El test y el código actual permiten verificar este aspecto técnico, pero no identifican una respuesta de IA que lo haya originado.
- **Revisión del grupo:** No consta en la evidencia consultada.

### Carga de relaciones de pedidos

- **Conversación original con IA:** No disponible.
- **Cambio rastreable:** Los DataLoaders agrupan la carga de relaciones. `tests/graphql.n-plus-1.test.ts` comprueba dos llamadas al adaptador SQL al cargar veinte pedidos. `fdca10b` agrega la prueba y `553067e` registra el cambio de implementación.
- **Problema que se comprueba:** Evitar repetir consultas por cada pedido o producto.
- **Detección y corrección:** El test cuenta las llamadas al adaptador. Los commits muestran la prueba y el cambio; no bastan para reconstruir la conversación ni para documentar por sí solos la ejecución roja y verde.
- **Revisión del grupo:** No consta en la evidencia consultada.

### Límites de listas en SQL

- **Conversación original con IA:** No disponible.
- **Cambio rastreable:** Las consultas de listas aplican límites en SQL. `tests/graphql.paginas.test.ts` comprueba límites y parámetros para catálogo, pedidos, relaciones, reseñas y usuarios. `f6a7a99` y `c18376a` documentan específicamente la prueba y la implementación de paginación de reseñas.
- **Problema que se comprueba:** Recortar la respuesta después de leer todas las filas no limita el trabajo de la base de datos.
- **Detección y corrección:** Los tests revisan los parámetros y topes usados por las consultas. Los commits citados para reseñas no deben interpretarse como evidencia del historial completo de todas las listas.
- **Revisión del grupo:** No consta en la evidencia consultada.

### Actualización de la cola de barra

- **Conversación original con IA:** No disponible.
- **Cambio rastreable:** `c941f8e` aclara en la especificación que la cola debe actualizarse tras las mutaciones; `bf8321b` ajusta el test E2E para esperar esa actualización.
- **Problema registrado:** El recorrido podía consultar el pedido antes de que la lista reflejara el cambio de estado.
- **Detección y corrección:** Los commits permiten rastrear el ajuste de especificación y de espera del test. No acreditan qué respuesta de IA originó el problema ni que una ejecución E2E reciente haya pasado.
- **Revisión del grupo:** No consta en la evidencia consultada.

### Privacidad de `Pedido.cliente`

- **Conversación original con IA:** No disponible en una exportación.
- **Comportamiento comprobable en el proyecto:** El test actual `tests/graphql.campo-sensible.test.ts` comprueba que visitantes y otros clientes reciben `null`, mientras que el dueño y el personal pueden ver el campo.
- **Problema descrito en el registro de trabajo:** Se indicó que una primera ejecución del test mostró el nombre `Ana` a un visitante. No se encontró un registro de esa ejecución que permita verificarla de forma independiente.
- **Corrección comprobable:** El resolver y el test actuales cubren la autorización del campo para esos perfiles. Estos cambios están en el estado de trabajo actual; no se atribuyen aquí a una respuesta específica de IA.
- **Revisión del grupo:** Requiere la sesión original o confirmación de quienes participaron.

### Observaciones sobre las fallas GraphQL 25–32

- **Conversación original con IA:** No disponible. No se puede atribuir a una respuesta concreta la preparación o interpretación de estas comprobaciones.
- **Registro existente:** `docs/SEGURIDAD-GRAPHQL.md` describe observaciones manuales además de los tests automatizados.
- **Problema descrito en ese registro:** Se relata que una solicitud JSON enviada desde PowerShell tuvo un cuerpo mal formado y produjo `entity.parse.failed`.
- **Corrección descrita:** El documento indica que las solicitudes se enviaron luego desde archivos JSON válidos.
- **Límite de la evidencia:** No se encontraron exportaciones de sesión ni capturas de las solicitudes y respuestas originales. Estos detalles quedan como un registro pendiente de corroboración, no como resultados verificados independientemente.
- **Revisión del grupo:** Requiere confirmación de quienes realizaron las observaciones.

## Pendiente para completar la bitácora

El grupo debe recuperar o aportar, sin reconstruir de memoria como si fueran citas, las interacciones reales: qué se pidió al agente, qué devolvió, qué estaba mal o era inseguro, cómo se detectó y cómo se corrigió. También debe identificar las revisiones o decisiones del grupo únicamente cuando pueda respaldarlas.

Faltan las tres exportaciones requeridas en `docs/sesiones/`. Los commits y tests sirven para rastrear cambios y comprobar aspectos técnicos, pero no permiten reconstruir conversaciones, acreditar por sí solos pruebas históricas ni atribuir tareas o decisiones a integrantes. Hasta completar esa evidencia, estos siete casos son registros técnicos y no siete interacciones con IA verificadas.
