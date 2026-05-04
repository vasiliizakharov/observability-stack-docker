# Observability Stack — Docker Compose

Production-ready monitoring stack in one `docker compose up`: Prometheus + Grafana + Loki + Alertmanager + Promtail + Node Exporter.

## What's included

- **Prometheus** (TSDB) — metrics storage, 15s scrape, 90d retention
- **Grafana** — pre-provisioned datasources, dashboards
- **Loki** — log aggregation (cheap structured storage)
- **Promtail** — log shipper to Loki
- **Alertmanager** — alert routing (Telegram/email/Slack)
- **Node Exporter** — host metrics

## Quick start

```bash
git clone https://github.com/vasiliizakharov/observability-stack-docker.git
cd observability-stack-docker
cp .env.example .env
# edit .env — set GRAFANA_ADMIN_PASSWORD
docker compose up -d
```

Access:
- Grafana: http://localhost:3000 (admin / from .env)
- Prometheus: http://localhost:9090
- Loki: http://localhost:3100
- Alertmanager: http://localhost:9093

## Architecture

```
[Apps] → metrics → Prometheus → Grafana
[Apps] → logs    → Promtail → Loki → Grafana
                                     ↓
                                Alertmanager → Telegram/Email
```

## License

MIT
