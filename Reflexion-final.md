# Reflexión final

## 1. ¿Qué diferencia hay entre monitoreo y observabilidad? Ejemplo con este taller

El **monitoreo** es vigilar cosas que ya sé que pueden fallar: defino una métrica, le pongo un umbral y me avisa cuando se pasa. La **observabilidad** es poder preguntarle al sistema cosas que no había previsto y encontrar la respuesta con lo que ya está emitiendo (métricas, logs y trazas).

En el taller se vieron las dos. Cuando metí `tasaError=0.3`, `TasaDeErroresAlta` pasó a Firing: eso es monitoreo, me dijo que más del 5 % de las peticiones estaban fallando, pero no dónde ni por qué. Para eso necesité la observabilidad: saqué el `traceId` de la línea `ERROR` de `pedidos`, lo busqué en los logs de `inventario` y abrí la traza `71be46d` en Jaeger, donde vi que el error nacía en el span de `inventario` y subía hasta `pedidos`. Esa pregunta ("¿qué servicio falló en esta petición?") no estaba en ninguna regla, y aun así pude responderla.

## 2. ¿Por qué la latencia se mide con percentiles y no con el promedio?

Porque el promedio esconde a los que esperan más. Un ejemplo inventado, solo para ver el efecto: si 90 peticiones tardan 10 ms y 10 tardan 2 segundos, el promedio da unos 209 ms. Ese número no describe a nadie: la mayoría esperó 10 ms y unos pocos esperaron 200 veces más. El **p95**, en cambio, dice que el 95 % de las peticiones tardó menos de X, y ahí sí se vería el problema de las lentas.

En el taller el p95 también es lo que usa la alerta (`LatenciaP95Alta`, umbral de 500 ms) y lo que calcula la consulta 6 con `histogram_quantile` a partir de los buckets del histograma. Sano daba 1.5 ms en `inventario` y 9.5 ms en `pedidos`; con `latenciaMs=800` subió a unos 800 ms y la alerta se disparó.

## 3. ¿Por qué los errores 404 y 409 no cuentan para la alerta de tasa de errores?

Porque no son fallas del servicio. Un 404 (el producto no existe) y un 409 (no hay stock) son respuestas **correctas** a una petición que no se puede cumplir: el servicio funcionó bien y le dijo al cliente que no. Son errores del cliente o del negocio, mientras que los 5xx son errores del servidor, y la alerta existe para avisarle a quien opera el sistema que algo está roto.

Los números del taller lo muestran: la consulta 7 dio unos 221 pedidos con `producto_inexistente` y 217 con `sin_stock` en 5 minutos, o sea alrededor del 15 % de los pedidos. Si esos contaran, la alerta saltaría con tráfico completamente normal y se volvería ruido que nadie atiende. Eso sí, esos pedidos se pueden seguir en la métrica propia y en Jaeger (la primera traza que abrí salía roja por esto).

## 4. ¿Qué pasaría con las trazas si `InventarioClienteHttp` usara `RestClient.create()`?

La llamada de `pedidos` a `inventario` funcionaría igual, pero **se rompería la traza**. El `RestClient.Builder` que inyecta Spring Boot viene ya configurado con la instrumentación que agrega el encabezado `traceparent` a las peticiones salientes. Con `RestClient.create()` se crea un cliente "pelado", sin eso, así que `inventario` no recibiría el `traceId` y empezaría una traza nueva.

En Jaeger aparecerían **dos trazas separadas** en vez de una: una de `pedidos` y otra de `inventario`, sin relación. Ya no podría seguir una petición de punta a punta y tampoco serviría el recorrido del paso de correlación, porque el `traceId` del log de `pedidos` ya no aparecería en los logs de `inventario`.

## 5. ¿Qué tendría que agregar a este stack para obtener la bonificación de observabilidad de la entrega 3 en mi proyecto?

Mi proyecto es el sistema de soporte técnico para las aulas de la universidad, hecho en Node con Expo. La guía trae un checklist, y lo adaptaría así:

- **Métricas en cada servicio.** En Node no hay Actuator, así que usaría `prom-client` para exponer un endpoint `/metrics`, con un histograma de duración y un contador de peticiones por ruta y código. Después agregaría cada servicio como target en `prometheus.yml` y lo verificaría en UP.
- **Una métrica de negocio propia.** Por ejemplo, un contador de solicitudes de soporte por estado (creada, atendida, cancelada) y un gauge con el tamaño de la cola de prioridades, que es la parte más propia del proyecto.
- **Un dashboard aprovisionado desde el repositorio**, no armado a mano, con latencia p95, tasa de error y *throughput* de cada servicio, y con el umbral del **SLO definido en el Corte 2** como línea de referencia, igual que las líneas de 500 ms y 5 % de este taller.
- **Al menos una regla de alerta** sobre errores o latencia, con su `for`, para ver el Pending y el Firing.
- **Trazas que pasen por al menos dos componentes.** Con el SDK de OpenTelemetry para Node y exportación OTLP a Jaeger, por ejemplo entre la API y la parte que maneja la cola. Tendría que acordarme de lo que aprendí en la pregunta 4: usar clientes HTTP instrumentados para que se propague el `traceparent`, y excluir `/metrics` de las trazas porque Prometheus lo consulta cada pocos segundos.
- **Logs con `traceId`**, con un logger como `pino` que meta el id de la traza en cada línea, para poder hacer el mismo recorrido métrica → log → traza que hice aquí. Si alcanzo, centralizarlos en Loki.
- **Tráfico para que todo tenga datos.** Reutilizaría las pruebas de carga con k6 del Corte 2 para llenar el dashboard.
