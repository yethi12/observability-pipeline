# Observability Go Example

This project demonstrates an observability setup using Docker Compose. It includes services for monitoring, logging, and tracing using Traefik, Prometheus, Tempo, Loki, and Grafana.

## Services

- **Traefik**: A reverse proxy and load balancer.
- **Service1, Service2, Service3**: Example services that are routed through Traefik.
- **Prometheus**: A monitoring system and time series database.
- **Tempo**: A distributed tracing backend.
- **Loki**: A log aggregation system.
- **OpenTelemetry Collector**: Collects telemetry data from various sources.
- **Grafana**: A visualization tool for metrics, logs, and traces.

## Prerequisites

- Docker and Docker Compose installed on your machine.

## Usage

### Starting the Services

To start all services, run:

```bash
docker-compose up -d
```

### ccessing the Services
- Traefik Dashboard : http://localhost:8080
- Prometheus : http://localhost:9090
- Grafana : http://localhost:3000 (Default login: admin/admin)
### Configuration
- Traefik : Configured to route traffic to services based on path prefixes.
- Prometheus : Configuration file located at ./config-files/prometheus.yaml .
- Tempo : Configuration file located at ./config-files/tempo.yaml .
- Loki : Configuration file located at ./config-files/loki.yaml .
- OpenTelemetry Collector : Configuration file located at ./config-files/otel.yaml .

### Accessing Service1

To run and visualize Service1, use the following command:

```bash
curl http://localhost:8081/service1
```

### Stopping the Services
To stop all services, run:

```bash
docker-compose down
```




