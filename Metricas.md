# Métricas y PromQL

Todas las consultas se ejecutaron en <http://localhost:9090/query> con k6 generando 10 iteraciones por segundo. El resultado en texto de las 9 consultas está en [`evidencias/paso3-consultas-promql.txt`](https://github.com/EthianWhor/DYAS-Monitoreo/blob/main/evidencias/paso3-consultas-promql.txt).

## Targets en UP

Los dos servicios del job `tienda` (y el propio Prometheus) aparecen en **UP**: Prometheus logra leer `/actuator/prometheus` de `pedidos:8081` y de `inventario:8082`.

![Targets de Prometheus](https://github.com/EthianWhor/DYAS-Monitoreo/blob/main/evidencias/img/01-prometheus-targets.png?raw=true)

## Consulta 3 – Rate (peticiones por segundo)

```promql
sum by (application) (rate(http_server_requests_seconds_count{uri!~"/actuator.*"}[1m]))
```

| application | Resultado |
|---|---|
| inventario | **20,5 req/s** |
| pedidos | **19,1 req/s** |

![Consulta 3](https://github.com/EthianWhor/DYAS-Monitoreo/blob/main/evidencias/img/02-promql-consulta3-tabla.png?raw=true)
![Consulta 3 en gráfica](https://github.com/EthianWhor/DYAS-Monitoreo/blob/main/evidencias/img/02-promql-consulta3-grafica.png?raw=true)

**Interpretación:** cada servicio atiende unas 20 peticiones por segundo sin contar los scrapes de Prometheus. Cuadra con el script de k6. Cada iteración (10/s) hace un `GET` de stock a inventario y un `POST` a pedidos. Ese `POST` genera a su vez una reserva en inventario. Si el pedido queda en `201`, k6 hace además un `GET` a pedidos. Por eso los dos servicios reciben casi el doble de las iteraciones. La gráfica muestra el salto de 0 a ~20 req/s cuando arrancó k6.

## Consulta 5 – Errors (fracción de 5xx)

```promql
sum by (application) (rate(http_server_requests_seconds_count{uri!~"/actuator.*", status=~"5.."}[1m]))
  / sum by (application) (rate(http_server_requests_seconds_count{uri!~"/actuator.*"}[1m]))
```

| Momento | inventario | pedidos |
|---|---|---|
| Sin fallas | *Empty query result* | *Empty query result* |
| Con `tasaError=0.3` | **31,1 %** | **20,7 %** |

![Consulta 5 sin errores](https://github.com/EthianWhor/DYAS-Monitoreo/blob/main/evidencias/img/02-promql-consulta5-tabla.png?raw=true)
![Consulta 5 con errores](https://github.com/EthianWhor/DYAS-Monitoreo/blob/main/evidencias/img/12-promql-consulta5-con-errores.png?raw=true)

**Interpretación:** sin fallas no existe ninguna serie con `status=~"5.."`, así que el numerador está vacío y la división no devuelve nada. Eso no significa 0 %, significa que no hay datos que dividir. Con el simulador al 30 %, inventario falla en ~31 % de sus peticiones, como se esperaba. Pedidos muestra un porcentaje menor (~21 %) aunque contagia el error con `503`. La razón es que parte de su tráfico (`GET /api/pedidos/{id}`) no llama a inventario y no puede fallar por esa causa. La consulta por excepción confirma el origen: `FallaSimuladaException` (500) en inventario e `InventarioNoDisponibleException` (503) en pedidos.

![Errores por excepción](https://github.com/EthianWhor/DYAS-Monitoreo/blob/main/evidencias/img/12-promql-errores-por-excepcion.png?raw=true)

## Consulta 6 – Duration (latencia p95)

```promql
histogram_quantile(0.95, sum by (application, le) (rate(http_server_requests_seconds_bucket{uri!~"/actuator.*"}[1m])))
```

| application | Sin fallas | Con `latenciaMs=800` |
|---|---|---|
| inventario | **≈ 9–18 ms** | **≈ 814 ms** |
| pedidos | **≈ 85–118 ms** | **≈ 857 ms** |

![Consulta 6](https://github.com/EthianWhor/DYAS-Monitoreo/blob/main/evidencias/img/02-promql-consulta6-tabla.png?raw=true)

**Interpretación:** el 95 % de las peticiones de inventario tarda menos de ~18 ms. En pedidos el p95 es mayor porque cada `POST` incluye la llamada HTTP a inventario, y en los primeros minutos la JVM aún estaba "calentando" (JIT). Cuando se inyectó latencia, el p95 de **los dos** servicios superó los 800 ms. Pedidos queda un poco por encima de inventario porque suma su propio procesamiento a la espera. Una latencia que aparece en ambos servicios con el mismo valor sugiere que la causa está en la dependencia (inventario), cosa que luego confirma la traza.

## Consulta 7 – Métrica de negocio

```promql
sum by (resultado) (increase(pedidos_total[5m]))
```

| resultado | Pedidos en 5 min |
|---|---|
| confirmado | **≈ 1 542** |
| producto_inexistente | **≈ 131** |
| sin_stock | **≈ 114** |

![Consulta 7](https://github.com/EthianWhor/DYAS-Monitoreo/blob/main/evidencias/img/02-promql-consulta7-tabla.png?raw=true)

**Interpretación:** en los últimos 5 minutos se confirmaron ~1 542 pedidos. Unos 131 fallaron porque el producto (`tablet`) no existe y unos 114 porque `portatil` no tiene stock. Cada uno de esos casos es ~7 % del total, lo que coincide con k6: 1 de 13 opciones es `tablet` y 1 de 13 es `portatil`. Los valores no son enteros porque `increase` extrapola al borde de la ventana. Esta métrica responde una pregunta de negocio ("¿cuántas ventas se pierden por falta de stock?"), cosa que las métricas HTTP no pueden hacer.

## Consultas adicionales

| # | Resultado destacado |
|---|---|
| 1 `up{job="tienda"}` | `1` para los dos servicios. |
| 2 contador crudo | Solo crece (p. ej. 1 478 `POST` con `201`); por sí solo no dice nada sin `rate`. |
| 4 por código | Aparecen `200`, `201`, `404` y `409`; estos dos últimos son errores **del cliente**, no fallas del servicio. |
| 8 `inventario_stock` | `portatil` en 0; `teclado` y `mouse` cerca de 49 000 y bajando. |
| 9 heap | ~46 MB en inventario y ~30 MB en pedidos. |
