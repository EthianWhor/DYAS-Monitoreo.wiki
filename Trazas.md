# Trazas distribuidas

## Búsqueda en Jaeger

En <http://localhost:16686> se buscaron trazas del servicio **pedidos** con la operación `http post /api/pedidos`. Cada resultado tiene **3 spans** de los dos servicios: `inventario (1)` y `pedidos (2)`. La traza marcada en rojo fue una petición con error (409 por falta de stock).

![Búsqueda de trazas](https://github.com/EthianWhor/DYAS-Monitoreo/blob/main/evidencias/img/05-jaeger-busqueda.png?raw=true)

## Traza normal de `POST /api/pedidos`

Traza `0b79b55f9006133e5a9419ec843e0e05` (pedido confirmado, `201`):

![Traza normal](https://github.com/EthianWhor/DYAS-Monitoreo/blob/main/evidencias/img/05-jaeger-traza-normal.png?raw=true)

| Span | Servicio | Duración | Qué representa |
|---|---|---|---|
| `http post /api/pedidos` | pedidos | **6,1 ms** | La petición completa que recibió pedidos (span raíz). |
| `http post` | pedidos | **4,5 ms** | La llamada saliente a inventario con `RestClient`. |
| `http post /api/inventario/{producto}/reservas` | inventario | **1,5 ms** | La misma llamada vista desde inventario. Es hija del span anterior porque llegó con el encabezado `traceparent`. |

**Análisis:** inventario solo tardó 1,5 ms en reservar. La llamada vista desde pedidos tardó 4,5 ms, así que unos **3 ms** se fueron en la red entre contenedores y en el manejo HTTP (serializar, abrir la conexión, deserializar). El resto (~1,6 ms) fue trabajo propio de pedidos.

## Traza lenta (con `latenciaMs=800`)

Traza `1df3c0fd5114ada1603e02c0cb0b5d9e`, tomada con el simulador agregando 800 ms a cada operación de inventario:

![Traza lenta](https://github.com/EthianWhor/DYAS-Monitoreo/blob/main/evidencias/img/17-jaeger-traza-lenta.png?raw=true)

| Span | Servicio | Duración |
|---|---|---|
| `http post /api/pedidos` | pedidos | **804,1 ms** |
| `http post` | pedidos | **803,1 ms** |
| `http post /api/inventario/{producto}/reservas` | inventario | **800,9 ms** |

**Servicio responsable: inventario.** De los 804 ms de la petición, 800,9 ms (el 99,6 %) ocurren **dentro** del span de inventario. Pedidos solo agrega ~3 ms. Las barras de la línea de tiempo lo muestran a simple vista: el span naranja de inventario ocupa todo el ancho. Sin la traza, la alerta y el dashboard solo dirían que *los dos* servicios tienen un p95 de ~800 ms, y no se sabría cuál es la causa y cuál el afectado.

En la búsqueda de ese intervalo se ve el cambio de comportamiento: las trazas pasan de unos pocos ms a ~800 ms.

![Búsqueda con trazas lentas](https://github.com/EthianWhor/DYAS-Monitoreo/blob/main/evidencias/img/17-jaeger-busqueda-lentas.png?raw=true)

## Por qué no aparecen trazas de `/actuator`

`TrazasConfig` descarta los spans de `/actuator/prometheus` y `/actuator/health` antes de exportarlos. Prometheus y Docker los consultan cada pocos segundos y llenarían Jaeger de ruido. Sus métricas sí se siguen publicando.
