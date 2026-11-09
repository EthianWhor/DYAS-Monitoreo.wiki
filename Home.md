# Taller de Monitoreo y Observabilidad

**Curso:** Diseño y Arquitectura de Software – Universidad de La Sabana (2026)

## Integrantes

| Nombre | Correo institucional |
|---|---|
| Ethian White | ethianwhor@unisabana.edu.co |

## Propósito del taller

El objetivo fue instrumentar una aplicación de dos servicios (`pedidos` e `inventario`, Java 21 + Spring Boot 4.1) y montar, con un solo `docker compose up -d --build`, un stack de observabilidad completo:

- **Métricas:** Spring Boot Actuator + Micrometer las publican en `/actuator/prometheus`; **Prometheus** las recolecta cada 5 s y evalúa las reglas de alerta.
- **Dashboards:** **Grafana** muestra las métricas RED, las de negocio y las de la JVM en un dashboard aprovisionado desde el repositorio.
- **Trazas:** OpenTelemetry crea los spans y los envía por OTLP a **Jaeger**, donde se ve el recorrido de cada petición por los dos servicios.
- **Logs:** cada línea de log incluye el `traceId` y el `spanId`, lo que permite ir del log a la traza.

Con esto se recorrió el ciclo completo de diagnóstico: una **alerta** avisa que algo va mal, el **dashboard** muestra cuándo y en qué servicio, el **log** dice qué error ocurrió y la **traza** muestra en qué paso de la petición se originó.

## Estado de la entrega

| Requisito | Resultado |
|---|---|
| `mvn verify` | **BUILD SUCCESS**: 47 pruebas, 0 fallas, cobertura ≥ 80 % ([salida](https://github.com/EthianWhor/DYAS-Monitoreo/blob/main/evidencias/mvn-verify.txt)) |
| `docker compose up -d --build` | Los 5 contenedores arriba; `pedidos`, `inventario`, `prometheus` y `grafana` en *healthy* ([salida](https://github.com/EthianWhor/DYAS-Monitoreo/blob/main/evidencias/paso2-servicios.txt)) |
| Panel nuevo versionado | Fila **Paneles del equipo** en `grafana/dashboards/tienda.json`, comprobada tras `docker compose down -v` y `up -d` |
| Evidencias | Carpeta [`evidencias/`](https://github.com/EthianWhor/DYAS-Monitoreo/tree/main/evidencias) del repositorio |

## Contenido del Wiki

1. [Arquitectura de observabilidad](Arquitectura-de-observabilidad)
2. [Métricas y PromQL](Metricas)
3. [Dashboard en Grafana](Dashboard)
4. [Trazas distribuidas](Trazas)
5. [Alertas](Alertas)
6. [Correlación métrica → log → traza](Correlacion)
7. [Reflexión final](Reflexion-final)

## Cómo reproducir

```sh
git clone https://github.com/EthianWhor/DYAS-Monitoreo.git
cd DYAS-Monitoreo
mvn -B verify                       # requiere JDK 21 (o ejecútalo dentro de maven:3.9-eclipse-temurin-21)
docker compose up -d --build
docker compose run --rm k6          # tráfico durante 5 minutos
```

Interfaces: Prometheus <http://localhost:9090>, Grafana <http://localhost:3000>, Jaeger <http://localhost:16686>.
