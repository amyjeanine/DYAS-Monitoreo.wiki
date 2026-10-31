# Inicio

**Taller de Monitoreo y Observabilidad con Prometheus, Grafana y Jaeger**
Diseño y Arquitectura de Software · Universidad de La Sabana · Prof. César Vega

## Integrante

Este taller lo hice de forma **individual**.

| Nombre | Correo institucional |
|---|---|
| Amy Jeanine Nossa Ramírez | amynora@unisabana.edu.co |

## Para qué hice este taller

La idea era ver qué pasa con un sistema una vez que ya está corriendo. La tienda del taller tiene dos servicios (`pedidos` e `inventario`) y alrededor armé el stack para mirarlos por dentro: **Prometheus** guarda y consulta métricas, **Grafana** las dibuja en un dashboard y **Jaeger** muestra el recorrido de cada petición entre los dos servicios. Además provoqué errores y lentitud a propósito para ver cómo se ven en las alertas, en el dashboard y en las trazas.

## Qué hay en esta Wiki

| Página | Qué muestra |
|---|---|
| [Arquitectura de observabilidad](Arquitectura-de-observabilidad) | Mi diagrama del stack y qué hace cada pieza |
| [Métricas](Metricas) | Targets en UP y las consultas PromQL 3, 5, 6 y 7 con su interpretación |
| [Dashboard](Dashboard) | El dashboard con tráfico de k6 y el panel nuevo que agregué |
| [Trazas](Trazas) | Una traza normal y una lenta, con el servicio responsable |
| [Alertas](Alertas) | `Pending`, `Firing` y de vuelta a `Inactive` |
| [Correlación](Correlacion) | Del dashboard al log y del log a la traza |
| [Reflexión final](Reflexion-final) | Las cinco preguntas del taller |

## Estado del repositorio

- `mvn verify` termina en **BUILD SUCCESS** con 47 pruebas en verde y la cobertura mínima cumplida.
- La integración continua (GitHub Actions) está en verde en los dos commits que hice: `integrantes.txt` y el panel nuevo del dashboard.
- `docker compose up -d --build` levanta los cinco servicios (pedidos, inventario, Prometheus, Grafana y Jaeger) sin tocar nada a mano.

![mvn verify en verde](img/02-mvn-verify-47-tests-build-success.png)

![CI en verde](img/03-github-actions-ci-1-y-2-verdes.png)

## Cómo lo corrí (Windows 11, PowerShell, Docker Desktop)

```powershell
git clone https://github.com/amyjeanine/DYAS-Monitoreo.git
cd DYAS-Monitoreo
mvn verify
docker compose up -d --build
docker compose run --rm k6          # tráfico de prueba
```

| Servicio | URL |
|---|---|
| Grafana | http://localhost:3000 |
| Prometheus | http://localhost:9090 |
| Jaeger | http://localhost:16686 |

![Stack levantado y saludable](img/04-docker-compose-ps-healthy-y-push-panel.png)
