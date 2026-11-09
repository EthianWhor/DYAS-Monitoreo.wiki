# Dashboard en Grafana

El dashboard **Tienda - Observabilidad** se aprovisiona al arrancar Grafana desde `grafana/dashboards/tienda.json`. No se configuró nada a mano.

## Dashboard con tráfico de k6

![Dashboard completo](https://github.com/EthianWhor/DYAS-Monitoreo/blob/main/evidencias/img/03-grafana-dashboard-completo.png?raw=true)

## Explicación de cada panel

| Fila | Panel | Qué muestra | Qué se ve en la captura |
|---|---|---|---|
| Tráfico HTTP (RED) | **Peticiones por segundo** | *Rate* de cada servicio, sin `/actuator`. | Los dos servicios estables en ~20 req/s desde que arrancó k6. |
| | **Tasa de errores 5xx** | Fracción de peticiones con 5xx. El `or ... * 0` dibuja 0 cuando no hay errores. Línea roja en 5 %. | En 0 % mientras no hay fallas. |
| | **Latencia p95** | p95 por servicio con `histogram_quantile`. Línea roja en 500 ms. | Inventario en pocos ms; pedidos por debajo de 250 ms. |
| | **Peticiones por endpoint y código** | Rate por `application`, `method`, `uri` y `status`. | La mayoría de las peticiones son `200`/`201`, con una franja pequeña de `404` y `409`. |
| Métricas de negocio | **Pedidos por resultado (por minuto)** | `increase(pedidos_total[1m])` por resultado. | ~520 confirmados/min; ~40 sin stock y ~40 inexistentes. |
| | **Stock del inventario** | Gauge `inventario_stock` por producto. | El stock baja lentamente con cada pedido confirmado; `portatil` en 0. |
| JVM (USE) | **Memoria heap usada** | Heap de cada JVM. | Diente de sierra: la memoria sube y el *garbage collector* la libera. |
| | **Uso de CPU del proceso** | `process_cpu_usage`. | Entre 2 % y 12 %: el sistema está holgado. |
| **Paneles del equipo** | **Inventario: peticiones por segundo por endpoint** | *(nuevo)* Rate de inventario por `uri`. | ~10 req/s de consulta de stock y ~10 req/s de reservas. |
| | **Disponibilidad POST /api/pedidos (30 min, SLO 99 %)** | *(nuevo)* % de `POST /api/pedidos` que no terminó en 5xx en 30 min. Verde si ≥ 99 %, rojo si no. | 100 % sin fallas. |

## Paneles nuevos agregados por el equipo

![Paneles del equipo](https://github.com/EthianWhor/DYAS-Monitoreo/blob/main/evidencias/img/04-grafana-panel-nuevo.png?raw=true)

1. **Inventario: peticiones por segundo por endpoint** (el que pide el paso 4):

   ```promql
   sum by (uri) (rate(http_server_requests_seconds_count{application="inventario", uri!~"/actuator.*"}[1m]))
   ```

   Separa el tráfico de inventario por endpoint. Así se distinguen las consultas de stock que hace k6 directamente de las reservas que llegan desde pedidos, y también las llamadas a `/api/fallas` del simulador.

2. **Disponibilidad POST /api/pedidos (30 min, SLO 99 %)** (reto opcional 5, pensado para la entrega 3):

   ```promql
   1 - ((sum(increase(http_server_requests_seconds_count{application="pedidos", method="POST", uri="/api/pedidos", status=~"5.."}[30m])) or vector(0))
        / sum(increase(http_server_requests_seconds_count{application="pedidos", method="POST", uri="/api/pedidos"}[30m])))
   ```

   El `or vector(0)` evita que el panel quede vacío cuando no hay errores. Durante la prueba con 30 % de errores bajó a **93,42 %** y se puso en rojo, como se ve abajo.

Los dos paneles están guardados en `grafana/dashboards/tienda.json` (fila *Paneles del equipo*). Se comprobó que siguen ahí después de recrear el stack desde cero ([`evidencias/paso4-panel-persistente.txt`](https://github.com/EthianWhor/DYAS-Monitoreo/blob/main/evidencias/paso4-panel-persistente.txt)):

```sh
docker compose down -v
docker compose up -d
curl -s http://localhost:3000/api/dashboards/uid/tienda-observabilidad   # aparecen los paneles 12, 13 y 14
```

## El dashboard durante las fallas

Con `tasaError=0.3`, el panel de errores supera la línea del 5 % en los dos servicios. Aparece la serie `error_inventario` y el panel de disponibilidad cae a 93,42 %:

![Dashboard con errores](https://github.com/EthianWhor/DYAS-Monitoreo/blob/main/evidencias/img/11-grafana-errores.png?raw=true)

Vista de 20 minutos con el ciclo completo: tráfico normal, después errores (~22:27–22:32), después latencia de 800 ms (~22:32–22:34) y vuelta a la normalidad:

![Ciclo completo en el dashboard](https://github.com/EthianWhor/DYAS-Monitoreo/blob/main/evidencias/img/19-grafana-red-ciclo.png?raw=true)
