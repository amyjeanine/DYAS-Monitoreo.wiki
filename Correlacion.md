# Correlación: de la métrica al log y del log a la traza

Con una falla activa, esta fue la forma de llegar de "algo anda mal" a "esta petición falló aquí":

## 1. La métrica avisa

Con `tasaError=0.3`, la alerta `TasaDeErroresAlta` pasó a Firing y el panel *Tasa de errores 5xx* del dashboard superó la línea del 5 %. Eso me dice **que** hay un problema, pero no en qué petición.

![Alerta en Firing](img/14-alerta-TasaDeErroresAlta-FIRING.png)

![Panel de errores](img/15-dashboard-con-errores-5xx.png)

## 2. El log dice qué pasó y en qué petición

Busqué la última línea `ERROR` de `pedidos` y saqué de ella el `traceId` con una expresión regular:

```powershell
$linea = docker compose logs --tail 300 pedidos | Select-String "ERROR" | Select-Object -Last 1
$traza = [regex]::Match($linea.ToString(), '\[([0-9a-f]{32})-[0-9a-f]{16}\]').Groups[1].Value
"traceId: $traza"
docker compose logs --tail 500 inventario | Select-String $traza
```

![Logs de pedidos e inventario con el mismo traceId](img/16-logs-ERROR-pedidos-e-inventario-mismo-traceId.png)

```text
pedidos-1    | 2026-10-31T20:22:16.849Z ERROR 1 --- [pedidos]    [nio-8081-exec-8] [71be46de4c206da8d14964f3fd74adde-5381edc25f537427] e.u.dyas.tienda.comun.ManejadorErrores : Error al atender la solicitud: El inventario respondió 500
inventario-1 | 2026-10-31T20:22:16.845Z ERROR 1 --- [inventario] [nio-8082-exec-9] [71be46de4c206da8d14964f3fd74adde-aa84732194cf16ac] e.u.dyas.tienda.comun.ManejadorErrores : Error al atender la solicitud: Falla simulada en el servicio de inventario
```

- El bloque entre corchetes es `[traceId-spanId]`. El **traceId** es `71be46de4c206da8d14964f3fd74adde` y es **el mismo en los dos servicios**: así se sabe que son la misma petición.
- El **spanId** cambia (`5381edc25f537427` en `pedidos`, `aa84732194cf16ac` en `inventario`) porque cada servicio registra su propio span.
- Se lee la historia al revés de como pasó: `inventario` falló a propósito (…845Z) y 4 milisegundos después `pedidos` registró que el inventario le respondió 500 (…849Z). Las horas están en UTC; en Bogotá son las 15:22:16.

## 3. La traza muestra el recorrido

Abrí la traza con ese traceId en `http://localhost:16686/trace/71be46de4c206da8d14964f3fd74adde`:

![Traza con error en Jaeger](img/17-jaeger-traza-error-71be46d-spans-en-rojo.png)

La traza `71be46d` dura 9.9 ms, tiene 3 spans y **los tres están marcados en rojo**: la petición entrante a `pedidos`, la llamada saliente y el span de `inventario`, que es donde nace el error (1.7 ms). Si abro el span de `inventario`, aparece la excepción de la falla simulada (`FallaSimuladaException`).

## Resumen del recorrido

| Paso | Herramienta | Qué respondió |
|---|---|---|
| 1 | Alerta y dashboard (métrica) | Hay más de 5 % de errores 5xx |
| 2 | Logs | La petición `71be46de…` falló por una falla simulada en `inventario` |
| 3 | Jaeger (traza) | El error empezó en el span de `inventario` y subió por `pedidos` |

La métrica avisa, el log cuenta qué pasó y la traza muestra por dónde pasó la petición. Ninguna de las tres cosas sola me habría dado la respuesta completa.
