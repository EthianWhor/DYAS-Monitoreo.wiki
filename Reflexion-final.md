# Reflexión final

## ¿Qué diferencia hay entre monitoreo y observabilidad? Ejemplo con este taller

El **monitoreo** responde preguntas que se definieron de antemano y avisa cuando una condición conocida se cumple. En el taller son las reglas `TasaDeErroresAlta` y `LatenciaP95Alta`: alguien decidió que más de 5 % de 5xx o un p95 mayor a 500 ms es un problema, y Prometheus lo vigila.

La **observabilidad** es poder responder preguntas **nuevas** a partir de los datos que el sistema ya produce, sin desplegar código nuevo. Cuando disparamos la latencia, la alerta se encendió en **los dos** servicios con valores casi iguales (814 ms y 857 ms). El monitoreo no podía decir cuál era la causa. Con las trazas preguntamos "¿dónde se fue el tiempo de *esta* petición?" y encontramos que 800,9 de los 804 ms estaban dentro de inventario. Con los errores pasó igual: el log de pedidos solo decía *"El inventario respondió 500"*, y con el traceId llegamos al log y al span de inventario con la causa real (`FallaSimuladaException`). Nadie había escrito una alerta para "¿qué excepción causa los 503 de pedidos?", pero los datos permitieron responderlo.

## ¿Por qué la latencia se mide con percentiles y no con el promedio?

Porque el promedio esconde a los usuarios que peor la pasan. En el resumen de k6 de esta práctica, la **mediana** fue **2,9 ms** y el **promedio** **92 ms**, pero el **p95** fue **803 ms**. El promedio no describe a ningún usuario real: la mayoría tuvo respuestas de pocos ms y una minoría esperó casi un segundo. Un SLO del tipo "el 95 % de las peticiones responde en menos de 500 ms" sí dice cuántos usuarios quedan fuera del objetivo. Además, como Micrometer publica los *buckets* del histograma, Prometheus puede calcular el p95 de **todas** las instancias juntas con `histogram_quantile`. Un promedio de promedios no se puede agregar correctamente.

## ¿Por qué los errores 404 y 409 no cuentan para la alerta de tasa de errores?

Porque son errores **del cliente** (familia 4xx), no fallas del servicio. Un `404` en `tablet` significa que el producto no existe. Un `409` en `portatil` significa que no hay stock. En los dos casos el servicio funcionó bien y respondió lo correcto. Si contaran, la alerta estaría disparada todo el tiempo: en esta prueba eran ~7 % + ~7 % del tráfico, por encima del umbral del 5 %. Nadie del equipo podría hacer nada para "arreglarlo", y eso entrena al equipo a ignorar las alertas. Los 5xx sí indican que el servicio falló (excepción, dependencia caída) y requieren acción. Los 4xx tienen su propio lugar: la métrica de negocio `pedidos_total{resultado="sin_stock"}` sirve para decidir, por ejemplo, reabastecer.

## ¿Qué pasaría con las trazas si `InventarioClienteHttp` usara `RestClient.create()`?

La llamada a inventario seguiría funcionando, pero el cliente **no tendría la instrumentación de Micrometer/OpenTelemetry**. Pasarían dos cosas:

1. No se agregaría el encabezado `traceparent`. Inventario no conocería el traceId de pedidos y abriría **una traza nueva**. En Jaeger aparecerían **dos trazas separadas** (una de pedidos y otra de inventario) en lugar de una sola de 3 spans, y el grafo `pedidos → inventario` desaparecería.
2. Tampoco existiría el span `http post` de la llamada saliente ni su métrica `http_client_requests`. No se podría medir el tiempo perdido en la red.

En la práctica, el recorrido del paso 7 dejaría de funcionar: el traceId del log de pedidos **no** aparecería en los logs de inventario y no habría forma confiable de unir los dos lados de una misma petición.

## ¿Qué hay que agregar a este stack para obtener la bonificación de observabilidad de la entrega 3?

Para nuestro proyecto planeamos:

1. **Instrumentar cada servicio del proyecto** con Actuator, `micrometer-registry-prometheus` y `spring-boot-starter-opentelemetry` (o el SDK equivalente si algún componente no es Java). Copiar las propiedades de `application.properties` con el `spring.application.name` de cada servicio.
2. **Usar siempre los clientes autoconfigurados** (`RestClient.Builder` / `WebClient.Builder`) para que la traza atraviese todos los servicios.
3. **Copiar `prometheus/` y `grafana/`** y los servicios del `docker-compose.yaml`, cambiando los *targets* por nuestros servicios.
4. **Ligar el tablero al SLO del Corte 2**: p95, tasa de error y *throughput* por servicio, con el umbral del SLO como línea de referencia. El panel de **disponibilidad con SLO 99 %** que agregamos en este taller es la plantilla para eso.
5. **Al menos una métrica de negocio propia** de nuestro dominio (por ejemplo, operaciones confirmadas y rechazadas), con su panel.
6. **Reglas de alerta** de errores y latencia derivadas del SLO, con `for:` para evitar falsos positivos. Idealmente con **Alertmanager** para que avisen al equipo.
7. Opcionalmente, **centralizar los logs con Loki** (Grafana Alloy como agente) para buscar por traceId desde Grafana en vez de `docker compose logs`, que solo sirve en una máquina.

## Aprendizajes

- Las tres señales se complementan: la **métrica** detecta, el **log** explica y la **traza** localiza.
- La configuración como código (dashboard, fuentes de datos y reglas en el repositorio) hizo que recrear el stack desde cero con `docker compose down -v && up -d` dejara todo igual, incluido nuestro panel.
- Una falla en una dependencia se "contagia": inventario falló al 30 % y pedidos mostró 18–21 % de 503. Sin trazas habría sido fácil culpar al servicio equivocado.
- Las ventanas de tiempo (`[1m]`, `for: 30s`) son un compromiso entre ruido y velocidad de detección: la alerta tardó ~50 s en dispararse y ~60 s en apagarse.
