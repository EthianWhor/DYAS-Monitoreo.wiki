# Arquitectura de observabilidad

## Diagrama del stack

```mermaid
flowchart LR
    k6["k6<br/>generador de tráfico"] -->|POST /api/pedidos<br/>GET /api/pedidos/id| P
    k6 -->|GET /api/inventario/producto| I

    subgraph App["Aplicación (misma imagen dyasmonitoreo/tienda:1.0)"]
        P["pedidos :8081"] -->|"POST /reservas<br/>+ encabezado traceparent"| I["inventario :8082<br/>+ simulador de fallas"]
    end

    subgraph Obs["Stack de observabilidad"]
        PR["Prometheus :9090<br/>scrape + reglas de alerta"]
        G["Grafana :3000<br/>dashboard aprovisionado"]
        J["Jaeger :16686<br/>almacena y muestra trazas"]
    end

    PR -.->|"pull: GET /actuator/prometheus cada 5 s"| P
    PR -.->|"pull: GET /actuator/prometheus cada 5 s"| I
    P ==>|"push: spans por OTLP/HTTP :4318"| J
    I ==>|"push: spans por OTLP/HTTP :4318"| J
    G -->|PromQL| PR
    G -->|consulta por traceId| J
```

Las flechas punteadas son **pull** (Prometheus inicia la conexión), las gruesas son **push** (los servicios envían sus spans). Las flechas sólidas son peticiones normales.

## Qué hace cada componente (en mis palabras)

| Componente | Qué hace | Por qué hace falta |
|---|---|---|
| **pedidos** | Recibe el pedido, llama a inventario para reservar unidades y responde `201`, `404`, `409` o `503`. Cuenta los pedidos por resultado con un `Counter` (`pedidos_total`). | Es el servicio "de cara al usuario"; su latencia y sus errores son los que siente el cliente. |
| **inventario** | Guarda el stock en memoria, publica el `Gauge` `inventario_stock` y tiene un simulador para inyectar latencia y errores en caliente (`/api/fallas`). | Es la dependencia: cuando falla o se pone lento, el problema se "propaga" a pedidos. Sirve para practicar el diagnóstico. |
| **Spring Boot Actuator + Micrometer** | Miden automáticamente las peticiones HTTP (conteo, duración en *buckets*), la JVM y las métricas propias, y las exponen en texto en `/actuator/prometheus`. | Sin ellos habría que escribir a mano cada métrica. |
| **OpenTelemetry (Micrometer Tracing)** | Crea un span por cada petición entrante y saliente, propaga el `traceparent` con el `RestClient.Builder` autoconfigurado y exporta los spans por OTLP. También pone el `[traceId-spanId]` en los logs. | Es lo que permite ver una petición como **una sola traza** a través de los dos servicios. |
| **Prometheus** | Cada 5 s visita el endpoint de métricas de cada servicio (scrape), guarda las series de tiempo y cada 5 s evalúa `TasaDeErroresAlta` y `LatenciaP95Alta`. | Es la base de datos de métricas y el motor de alertas. |
| **Grafana** | Al arrancar crea las fuentes Prometheus y Jaeger y carga el dashboard `tienda.json` desde el repositorio. Grafica consultas PromQL. | Convierte números en gráficas que se entienden de un vistazo; al estar versionado, todo el equipo ve lo mismo. |
| **Jaeger** | Recibe los spans por OTLP (4317 gRPC / 4318 HTTP), los arma en trazas y permite buscarlas por servicio, operación, duración o traceId. También calcula el grafo de dependencias. | Responde "¿en qué servicio y en qué paso se fue el tiempo o se originó el error?". |
| **k6** | Genera tráfico constante (10 iteraciones/s ≈ 28 peticiones/s) mezclando productos válidos, sin stock e inexistentes. | Sin tráfico no hay datos que observar. |

## Grafo calculado por Jaeger

Jaeger deduce la arquitectura a partir de las propias trazas: `pedidos → inventario`, con el número de llamadas observadas.

![Grafo de dependencias en Jaeger](https://github.com/EthianWhor/DYAS-Monitoreo/blob/main/evidencias/img/05-jaeger-arquitectura.png?raw=true)
