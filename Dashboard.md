# Dashboard

El dashboard **Tienda - Observabilidad** se carga solo al levantar Grafana, porque está aprovisionado desde `grafana/dashboards/tienda.json`. Esta captura es con tráfico de k6 y con el panel nuevo al final:

![Dashboard con tráfico](img/07-dashboard-sano-con-panel-nuevo.png)

![Dashboard, vista de la parte superior](img/07b-dashboard-sano-trafico-k6.png)

## Qué muestra cada panel

| Fila | Panel | Qué me dice |
|---|---|---|
| Tráfico HTTP (RED) | **Peticiones por segundo** | *Rate*. Cuánto tráfico recibe cada servicio (consulta 3). |
| | **Tasa de errores 5xx** | *Errors*. Qué parte de las peticiones falla, con una línea roja en el 5 % que es el umbral de la alerta (consulta 5). |
| | **Latencia p95** | *Duration*. Lo que tarda el 95 % de las peticiones, con una línea roja en 500 ms (consulta 6). |
| | **Peticiones por endpoint y código de estado** | Qué rutas se usan y con qué código responden; ahí se ven los 404 y 409 del negocio. |
| Métricas de negocio | **Pedidos por resultado (por minuto)** | Confirmados contra rechazados por producto inexistente o sin stock. |
| | **Stock del inventario** | Unidades disponibles por producto; baja a medida que se confirman pedidos. |
| JVM (USE) | **Memoria heap usada** | Cuánta memoria usa cada JVM; el serrucho es el recolector de basura limpiando. |
| | **Uso de CPU del proceso** | Cuánta CPU consume cada servicio. |
| **Nuevo (mío)** | **Peticiones por endpoint de inventario** | Peticiones por segundo de cada ruta de `inventario`. |

## Panel nuevo que agregué

Agregué el panel **Peticiones por endpoint de inventario** con esta consulta:

```promql
sum by (uri) (rate(http_server_requests_seconds_count{application="inventario", uri!~"/actuator.*"}[1m]))
```

Sirve para ver qué ruta de `inventario` concentra el tráfico: con k6 se ven sobre todo la consulta de stock y las reservas, y cuando activo el simulador aparece también `/api/fallas`.

### Cómo lo guardé en el repositorio

Grafana no me mostraba el botón *Edit* (entraba como visor anónimo), así que agregué el panel con id 12 directamente en `grafana/dashboards/tienda.json`:

```json
{
  "id": 12,
  "type": "timeseries",
  "title": "Peticiones por endpoint de inventario",
  "description": "Rate: peticiones por segundo que recibe cada endpoint del servicio de inventario.",
  "datasource": { "type": "prometheus", "uid": "prometheus" },
  "gridPos": { "x": 0, "y": 35, "w": 24, "h": 8 },
  "fieldConfig": { "defaults": { "unit": "reqps" }, "overrides": [] },
  "targets": [
    {
      "refId": "A",
      "expr": "sum by (uri) (rate(http_server_requests_seconds_count{application=\"inventario\", uri!~\"/actuator.*\"}[1m]))",
      "legendFormat": "{{uri}}"
    }
  ]
}
```

*(Dejé el JSON resumido; el completo está en el archivo del repositorio.)*

- Commit: `73909a3` — "Agrega panel de peticiones por endpoint de inventario al dashboard".
- Para comprobar que quedó versionado hice `docker compose down -v` y `docker compose up -d`: el panel siguió ahí, porque Grafana lo carga del archivo y no de su base de datos.
- La integración continua del commit pasó en verde (CI #2).

No modifiqué `prometheus/alertas.yml`.
