# Alertas

Las reglas están en `prometheus/alertas.yml` y **no se modificaron**:

- **`TasaDeErroresAlta`**: más del 5 % de las peticiones de un servicio terminan en 5xx durante 30 s (`for: 30s`). Severidad crítica.
- **`LatenciaP95Alta`**: el p95 de un servicio supera 500 ms durante 30 s. Severidad advertencia.

Ambas agrupan por `application`, así que hay una instancia de alerta por servicio. Cronología completa: [`evidencias/paso6-fallas.txt`](https://github.com/EthianWhor/DYAS-Monitoreo/blob/main/evidencias/paso6-fallas.txt).

## 1. Estado inicial: Inactive

Con tráfico normal, las dos reglas están en **Inactive**.

![Alertas inactivas al inicio](https://github.com/EthianWhor/DYAS-Monitoreo/blob/main/evidencias/img/08-alertas-inactive-inicial.png?raw=true)

## 2. `TasaDeErroresAlta`: Pending → Firing

```sh
curl -s -X POST "http://localhost:8082/api/fallas?tasaError=0.3"   # 03:27:16 UTC
# {"latenciaMs":0,"tasaError":0.3}
```

- **03:27:33 UTC** (17 s después): la alerta pasa a **Pending**, primero en inventario y 5 s más tarde en pedidos. La ventana `[1m]` necesita unos segundos para reflejar los errores.

  ![Errores en Pending](https://github.com/EthianWhor/DYAS-Monitoreo/blob/main/evidencias/img/09-alerta-errores-pending.png?raw=true)

- **30 s después** (`for: 30s`): pasa a **Firing** en los dos servicios. Inventario porque es el que falla y pedidos porque responde `503` cuando inventario falla:

  ```
  TasaDeErroresAlta inventario firing  29.06% de las peticiones terminan en error 5xx (umbral: 5%).
  TasaDeErroresAlta pedidos    firing  17.66% de las peticiones terminan en error 5xx (umbral: 5%).
  ```

  ![Errores en Firing](https://github.com/EthianWhor/DYAS-Monitoreo/blob/main/evidencias/img/10-alerta-errores-firing-detalle.png?raw=true)

**Panel de errores en el mismo intervalo:** las dos curvas superan la línea roja del 5 % (inventario ~30 %, pedidos ~20 %). En *Pedidos por resultado* aparece la serie `error_inventario` y la disponibilidad del SLO cae a 93,42 %.

![Panel de errores en el mismo intervalo](https://github.com/EthianWhor/DYAS-Monitoreo/blob/main/evidencias/img/11-grafana-errores.png?raw=true)

## 3. `LatenciaP95Alta`: Pending → Firing

```sh
curl -s -X POST "http://localhost:8082/api/fallas?latenciaMs=800"   # 03:32:00 UTC
# {"latenciaMs":800,"tasaError":0.0}   <- la tasa de error vuelve a 0
```

- **03:32:08 UTC**: **Pending** en los dos servicios.

  ![Latencia en Pending](https://github.com/EthianWhor/DYAS-Monitoreo/blob/main/evidencias/img/14-alerta-latencia-pending.png?raw=true)

- **~30 s después**: **Firing**. Al mismo tiempo `TasaDeErroresAlta` volvió a Inactive, porque la nueva llamada reemplazó la configuración y los errores desaparecieron:

  ```
  LatenciaP95Alta inventario firing  El p95 de la latencia es 813.6ms (umbral: 500 ms).
  LatenciaP95Alta pedidos    firing  El p95 de la latencia es 857.2ms (umbral: 500 ms).
  ```

  ![Latencia en Firing](https://github.com/EthianWhor/DYAS-Monitoreo/blob/main/evidencias/img/15-alerta-latencia-firing.png?raw=true)

  El panel **Latencia p95** sube por encima de la línea de 500 ms:

  ![Dashboard con latencia](https://github.com/EthianWhor/DYAS-Monitoreo/blob/main/evidencias/img/16-grafana-latencia.png?raw=true)

## 4. De vuelta a Inactive

```sh
curl -s -X DELETE http://localhost:8082/api/fallas   # 03:34:11 UTC
# {"latenciaMs":0,"tasaError":0.0}
```

Las alertas desaparecieron a las **03:35:13 UTC**, unos 60 s después. Es el tiempo que tarda la ventana `[1m]` en "olvidar" las peticiones lentas.

![Alertas inactivas al final](https://github.com/EthianWhor/DYAS-Monitoreo/blob/main/evidencias/img/18-alertas-inactive-final.png?raw=true)

## Resumen del ciclo

| Hora (UTC) | Acción | TasaDeErroresAlta | LatenciaP95Alta |
|---|---|---|---|
| antes de 03:27 | tráfico normal | Inactive | Inactive |
| 03:27:16 | `tasaError=0.3` | Inactive → **Pending** (03:27:33) → **Firing** | Inactive |
| 03:32:00 | `latenciaMs=800` | → Inactive | **Pending** (03:32:08) → **Firing** |
| 03:34:11 | `DELETE /api/fallas` | Inactive | → **Inactive** (03:35:13) |

![Ciclo completo en Grafana](https://github.com/EthianWhor/DYAS-Monitoreo/blob/main/evidencias/img/19-grafana-red-ciclo.png?raw=true)

**Observación:** el `for: 30s` hace su trabajo. La alerta no se dispara con el primer error, solo cuando la condición se mantiene. Así se evitan avisos por picos de pocos segundos, a cambio de enterarse unos 50 s después de que empieza el problema.
