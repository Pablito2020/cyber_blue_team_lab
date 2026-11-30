# Server 1 deployment

Set these deployment values before starting:

| Value | Meaning |
|---|---|
| `GRAFANA_ADMIN_PASSWORD` | Initial password for Grafana user `admin`; change an existing password in Grafana. |
| `SERVER_2_IP` | Server 2's reachable private IPv4 address, without scheme or port. |
| `ALERT_WEBHOOK_URL` | Working HTTP(S) receiver accepting Alertmanager's generic webhook JSON, including resolved alerts. The example URL is a placeholder; replace it to receive notifications. A raw Slack/Discord webhook uses a different payload and needs a compatible adapter. |
| `BIND_IP`, `NODE_BIND_IP` | Local listen interfaces, default all interfaces. Keep Node Exporter reachable from Prometheus. |
| `LOKI_URL` | Alloy's push URL; the local default is already correct. |
