# Alertas

Prometheus tiene dos reglas en `prometheus/alertas.yml` (no las modifiqué):

| Alerta | Condición | `for` | Severidad |
|---|---|---|---|
| `TasaDeErroresAlta` | más del 5 % de las peticiones terminan en 5xx | 30 s | crítica |
| `LatenciaP95Alta` | p95 de latencia mayor a 0.5 s | 30 s | advertencia |

Una alerta pasa por tres estados: **Inactive** (la condición no se cumple), **Pending** (se cumple, pero todavía no pasaron los 30 s del `for`) y **Firing** (se cumplió durante todo el `for`). El `for` sirve para que un pico de un segundo no dispare la alerta.

## 1. Antes de provocar nada: todo en Inactive

![Alertas en Inactive](img/13-alertas-inactive-antes-de-fallas.png)

## 2. Errores: `TasaDeErroresAlta`

Activé el simulador con `curl.exe -s -X POST "http://localhost:8082/api/fallas?tasaError=0.3"` mientras k6 mandaba tráfico. Al cabo de un rato la alerta pasó a **Firing** para los dos servicios:

![TasaDeErroresAlta en Firing](img/14-alerta-TasaDeErroresAlta-FIRING.png)

| application | Valor | Activa hace |
|---|---|---|
| inventario | 0.289 (28.9 %) | ≈ 1 min |
| pedidos | 0.180 (18 %) | ≈ 51 s |

En el dashboard, en el mismo intervalo, el panel *Tasa de errores 5xx* se sale por encima de la línea roja del 5 % para los dos servicios:

![Dashboard con errores](img/15-dashboard-con-errores-5xx.png)

## 3. Latencia: `LatenciaP95Alta`

Cambié el simulador a `latenciaMs=800` (cada llamada reemplaza toda la configuración, así que los errores quedaron en 0):

```powershell
curl.exe -s -X POST "http://localhost:8082/api/fallas?latenciaMs=800"
# {"latenciaMs":800,"tasaError":0.0}
```

**Pending.** A los pocos segundos la regla empezó a cumplirse pero todavía no llegaba a los 30 s: ambas series quedaron en **Pending**, con p95 de 0.78 s en `inventario` y 0.83 s en `pedidos`, ya por encima del umbral de 0.5 s.

![LatenciaP95Alta en Pending](img/19-alerta-LatenciaP95Alta-PENDING.png)

**Firing.** Un poco después, ya con la condición sostenida durante los 30 s del `for`, pasó a **Firing** (rojo) para `inventario` y `pedidos`:

![LatenciaP95Alta en Firing](img/20-alerta-LatenciaP95Alta-FIRING.png)

En el dashboard el panel *Latencia p95* subió a unos 800 ms, muy por encima de la línea roja de 500 ms:

![Panel de latencia p95 sobre el umbral](img/21-dashboard-latencia-p95-sobre-500ms.png)

> Para mostrar el estado **Pending** usé `LatenciaP95Alta`, que fue la que alcancé a capturar. En `TasaDeErroresAlta` pasa exactamente igual: la regla tiene el mismo `for: 30s`.

## 4. Volver a la normalidad

```powershell
curl.exe -s -X DELETE http://localhost:8082/api/fallas
```

Con `DELETE` el simulador queda sin fallas. Las alertas no se apagan al instante: las consultas usan una ventana `[1m]` y tardan un poco en "olvidar" los datos de antes. Después de uno o dos minutos las dos están de nuevo en **Inactive**:

![Alertas de vuelta a Inactive](img/24-alertas-de-vuelta-INACTIVE.png)

Y el dashboard muestra la recuperación: la tasa de errores cae a 0 y el p95 baja de 800 ms.

![Dashboard recuperado](img/24b-dashboard-recuperado-tras-DELETE.png)
