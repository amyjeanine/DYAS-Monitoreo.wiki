# Métricas

## Targets en UP

En http://localhost:9090/targets los dos servicios del job `tienda` aparecen en **UP**, así que Prometheus logra leer `/actuator/prometheus` de `pedidos` (:8081) y de `inventario` (:8082).

![Targets en UP](img/05-prometheus-targets-UP.png)

## Consultas PromQL

Las cuatro consultas las ejecuté en http://localhost:9090/query mientras k6 mandaba tráfico (la 5 con errores activados, ver [Alertas](Alertas)).

### Consulta 3: peticiones por segundo (Rate)

```promql
sum by (application) (rate(http_server_requests_seconds_count{uri!~"/actuator.*"}[1m]))
```

| application | Resultado |
|---|---|
| inventario | 20.0 req/s |
| pedidos | 18.3 req/s |

![Consulta 3](img/06-query3-rate-peticiones-por-servicio.png)

**Interpretación.** Es cuántas peticiones por segundo recibe cada servicio en el último minuto, sin contar las que hace Prometheus a `/actuator`. k6 iba a 10 iteraciones por segundo y cada una le pega dos veces a cada servicio, por eso el resultado queda cerca de 20. Los contadores crudos solo crecen, entonces siempre hay que pasarlos por `rate` para que digan algo.

### Consulta 5: fracción de errores 5xx (Errors)

```promql
sum by (application) (rate(http_server_requests_seconds_count{uri!~"/actuator.*", status=~"5.."}[1m]))
/ sum by (application) (rate(http_server_requests_seconds_count{uri!~"/actuator.*"}[1m]))
```

Resultado con el simulador en `tasaError=0.3`:

| application | Resultado | En porcentaje |
|---|---|---|
| inventario | 0.200 | 20 % |
| pedidos | 0.119 | 11.9 % |

![Consulta 5](img/08-query5-tasa-errores-5xx.png)

**Interpretación.** Es la parte de las peticiones que terminan en error del servidor. Los dos servicios pasan del 5 %, que es el umbral de la alerta. Esta consulta solo cuenta los 5xx; los 404 y 409 no entran porque son respuestas normales del negocio (explico por qué en la [Reflexión](Reflexion-final)). Cuando no hay errores la consulta devuelve "Empty query result", porque no hay ninguna serie 5xx que dividir. En el panel del dashboard eso se arregla con `or ... * 0` para que se vea un 0.

### Consulta 6: latencia p95 (Duration)

```promql
histogram_quantile(0.95, sum by (application, le) (rate(http_server_requests_seconds_bucket{uri!~"/actuator.*"}[1m])))
```

Resultado con el sistema sano:

| application | Resultado |
|---|---|
| inventario | 0.0015 s (1.5 ms) |
| pedidos | 0.0095 s (9.5 ms) |

![Consulta 6](img/09-query6-latencia-p95.png)

**Interpretación.** El 95 % de las peticiones de `inventario` tarda menos de 1.5 ms y las de `pedidos` menos de 9.5 ms. `pedidos` es más lento porque dentro de su tiempo está esperando la respuesta de `inventario`. El umbral de la alerta es 0.5 s, así que sin fallas estamos muy lejos.

### Consulta 7: pedidos por resultado (métrica propia)

```promql
sum by (resultado) (increase(pedidos_total[5m]))
```

| resultado | Pedidos en 5 min |
|---|---|
| confirmado | ≈ 2563 |
| producto_inexistente | ≈ 221 |
| sin_stock | ≈ 217 |

![Consulta 7](img/10-query7-pedidos-por-resultado.png)

**Interpretación.** Esta no viene de Spring: es un contador que el código del taller incrementa según cómo termina cada pedido. De unos 3000 pedidos en 5 minutos, alrededor del 85 % se confirmó y el resto fue rechazado por negocio (el producto no existe o no hay stock). Los decimales aparecen porque `increase` extrapola el crecimiento a la ventana completa.
