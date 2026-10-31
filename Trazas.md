# Trazas

Las trazas las miré en Jaeger (http://localhost:16686) con *Service* `pedidos` y *Operation* `http post /api/pedidos`.

![Lista de trazas de POST /api/pedidos](img/11-jaeger-lista-trazas-pedidos.png)

## Traza normal: `6db4582`

Una traza de un pedido sin fallas, con dos servicios y tres spans:

![Traza normal](img/12-jaeger-traza-normal-6db4582.png)

| Span | Servicio | Qué es | Duración aprox. |
|---|---|---|---|
| `http post /api/pedidos` | pedidos | La petición que recibe `pedidos` (span raíz) | 6.2 ms |
| `http post` | pedidos | La llamada saliente hacia `inventario` | 4.7 ms |
| `http post /api/inventario/{producto}/reservas` | inventario | Lo que hace `inventario` al recibirla | 846 µs |

Se lee de arriba hacia abajo: cada span está dentro del anterior. `inventario` aparece como hijo de la llamada de `pedidos` porque recibió el encabezado `traceparent`, y por eso las dos mitades son una sola traza. El tiempo total (6.2 ms) se reparte entre lo que hace `pedidos` por su cuenta, el viaje por la red y los 846 µs que `inventario` tarda realmente.

La primera traza que abrí tenía un ícono rojo. Era un pedido rechazado por el negocio (un 404 o un 409): no es una falla del servicio, pero el span del cliente de `pedidos` sí se marca en rojo. Por eso para la traza "normal" elegí una con la columna *Errors* en `-`.

## Traza lenta: `a99d6c8`

Con `POST /api/fallas?latenciaMs=800` le agregué 800 ms de espera a `inventario`. En Jaeger puse *Min Duration* en `500ms` y ahí quedaron solo las trazas lentas, todas de entre 804 y 809 ms.

![Trazas de más de 500 ms](img/22-jaeger-trazas-lentas-min-500ms.png)

![Traza lenta](img/23-jaeger-traza-lenta-a99d6c8-inventario-responsable.png)

La traza `a99d6c8` dura **807 ms** y tiene los mismos tres spans que la normal, pero ahora los tres ocupan casi todo el ancho:

| Span | Servicio | Duración |
|---|---|---|
| `http post /api/pedidos` | pedidos | ≈ 807 ms |
| `http post` | pedidos | ≈ 807 ms |
| `http post /api/inventario/{producto}/reservas` | inventario | casi todo el tiempo (≈ 800 ms) |

**Servicio responsable: `inventario`.** Los dos spans de `pedidos` también salen largos, pero solo porque están esperando. El span más profundo de la cadena, el de `inventario`, es el que consume prácticamente todo el tiempo, y eso es lo que apunta a él. Sin la traza, con solo la métrica, vería que `pedidos` está lento (su p95 también subió) y sospecharía de `pedidos`.

Esto también se ve en la métrica: durante la prueba el p95 de los dos servicios subió a unos 800 ms, ver [Alertas](Alertas).
