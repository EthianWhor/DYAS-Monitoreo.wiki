# Correlación métrica → log → traza

Recorrido del paso 7 con los errores activados (`tasaError=0.3`). Salida completa en [`evidencias/paso7-correlacion-logs.txt`](https://github.com/EthianWhor/DYAS-Monitoreo/blob/main/evidencias/paso7-correlacion-logs.txt).

## 1. La métrica avisa

La alerta **`TasaDeErroresAlta`** está en *Firing* para `inventario` (29 %) y `pedidos` (18 %), y el panel de errores supera el 5 % (ver [Alertas](Alertas)). La métrica dice **que** algo falla y **en qué servicios**, pero no en qué petición ni por qué.

## 2. El log dice qué pasó y en qué petición

Se buscaron las líneas `ERROR` de **pedidos**:

```sh
docker compose logs pedidos | grep ERROR
```

```text
pedidos-1  | 2026-11-09T03:31:23.383Z ERROR 1 --- [pedidos] [io-8081-exec-23] [44ac60d7fc8122ca4b4f6982ac39081a-478c3000ce931b47] e.u.dyas.tienda.comun.ManejadorErrores   : Error al atender la solicitud: El inventario respondió 500
```

- **traceId:** `44ac60d7fc8122ca4b4f6982ac39081a`
- **spanId (pedidos):** `478c3000ce931b47`

Pedidos solo sabe que *inventario respondió 500*. Con el mismo traceId se buscó en el **otro** servicio:

```sh
docker compose logs inventario | grep 44ac60d7fc8122ca4b4f6982ac39081a
```

```text
inventario-1  | 2026-11-09T03:31:23.380Z ERROR 1 --- [inventario] [io-8082-exec-14] [44ac60d7fc8122ca4b4f6982ac39081a-5d00c0a26dd8168b] e.u.dyas.tienda.comun.ManejadorErrores   : Error al atender la solicitud: Falla simulada en el servicio de inventario
```

![Logs correlacionados](https://github.com/EthianWhor/DYAS-Monitoreo/blob/main/evidencias/img/13-logs-correlacion.png?raw=true)

- El **traceId es el mismo** en los dos servicios porque viajó en el encabezado `traceparent`.
- El **spanId cambia** (`478c3000…` en pedidos, `5d00c0a2…` en inventario) porque cada servicio registra su propio span dentro de la misma traza.
- El log de inventario es **3 ms anterior** (`.380Z` frente a `.383Z`): primero falló inventario y después pedidos registró la consecuencia. Ese log explica la **causa real**: `Falla simulada en el servicio de inventario`.

## 3. La traza muestra el recorrido

Se abrió `http://localhost:16686/trace/44ac60d7fc8122ca4b4f6982ac39081a`:

![Traza con error](https://github.com/EthianWhor/DYAS-Monitoreo/blob/main/evidencias/img/13-jaeger-traza-error.png?raw=true)

- Los **3 spans** tienen el ícono rojo de error y la traza atraviesa **2 servicios**.
- El span de inventario tiene `error = true`, `exception = FallaSimuladaException`, el evento `exception` con el mensaje *"Falla simulada en el servicio de inventario"* y **SpanID `5d00c0a26dd8168b`**, el mismo de la línea de log de inventario.
- Los spans de pedidos registran `InventarioNoDisponibleException`.

## Conclusión del recorrido

| Señal | Qué aportó | Identificador |
|---|---|---|
| **Métrica / alerta** | Hay ~30 % de errores 5xx en inventario y ~18 % en pedidos. | `application` |
| **Log de pedidos** | Esta petición falló porque inventario respondió 500. | traceId `44ac60d7…081a`, spanId `478c3000…` |
| **Log de inventario** | La causa raíz es la falla simulada. | mismo traceId, spanId `5d00c0a2…` |
| **Traza en Jaeger** | El error nació en el span de inventario y se propagó hacia arriba; duró 4,6 ms. | mismo traceId; SpanID `5d00c0a26dd8168b` |

El **traceId** une las tres señales: con un solo identificador se pasa de "algo está mal" a "esta petición falló en este span de este servicio por esta excepción".
