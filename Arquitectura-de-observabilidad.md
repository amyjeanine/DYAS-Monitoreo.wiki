# Arquitectura de observabilidad

Este es el diagrama que dibujé del stack. Las líneas punteadas son las que inicia Prometheus (**pull**) y las gruesas son las que inician los servicios (**push**).

![Diagrama de la arquitectura de observabilidad](img/arquitectura-observabilidad.png)

## Qué hace cada componente

**k6.** Es quien genera el tráfico. Cada iteración consulta el stock, crea un pedido y lo vuelve a consultar. Sin tráfico el dashboard queda vacío, así que lo uso para tener datos que mirar.

**pedidos (:8081).** Recibe los pedidos. Para confirmar uno le pregunta a `inventario` si hay stock, y en esa llamada le pasa el encabezado `traceparent`, que es lo que permite que las dos mitades queden en la misma traza.

**inventario (:8082).** Lleva el stock y tiene el simulador de fallas con el que le puedo meter errores (`tasaError`) o lentitud (`latenciaMs`) en caliente. Los dos servicios salen de la misma imagen Docker y solo cambia el perfil de Spring con el que arrancan.

**Prometheus (:9090).** Cada 5 segundos va él a leer `/actuator/prometheus` de cada servicio (pull), guarda esas métricas y evalúa las reglas de `alertas.yml`. Es el que decide cuándo una alerta pasa de `Inactive` a `Pending` y a `Firing`.

**Jaeger (:16686).** Recibe los spans que le mandan los servicios por OTLP (push) y los junta por `traceId` para mostrar el recorrido completo de una petición.

**Grafana (:3000).** No guarda datos. Le pregunta a Prometheus con PromQL para dibujar las métricas y abre las trazas en Jaeger. El dashboard y las fuentes de datos se cargan solas desde los archivos del repositorio (aprovisionamiento).

**Logs.** Cada línea de log de Spring Boot trae un bloque `[traceId-spanId]`. Es lo que me deja saltar del log a la traza.

## Métricas, trazas y logs: pull y push

Las métricas las va a buscar Prometheus, y por eso los servicios solo tienen que exponer una URL. Las trazas las empuja cada servicio hacia Jaeger, porque un span se genera en el momento en que pasa la petición y hay que enviarlo ya. Eso explica por qué en la configuración las métricas no se mandan por OTLP.
