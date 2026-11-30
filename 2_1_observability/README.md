# Assignment: Two-server monitoring and alerting

The supplied Docker Compose stack collects metrics and logs from two servers.
Deployment is already configured: Node Exporter collectors, Prometheus scrape
jobs, Alloy log pipelines, Grafana data sources, and Alertmanager delivery.
After the deployment values are set, **you only have two configuration tasks**.

## Your tasks

1. **Build one Grafana dashboard** that gives a brief overview of both servers:
   CPU, memory, disk, and network activity, plus a log view for each server.
   Use the supplied Prometheus and Loki data sources. Metrics and logs carry a
   `server` label with values `server_1` and `server_2`; use it to distinguish hosts.
2. **Write one Prometheus alert rule** that notifies you when Server 2's overall
   CPU usage is **above 80% for more than one minute**. Evaluate usage across the
   host's CPUs, rather than one core. Put the rule in
   `server_1/prometheus/rules/student-alerts.yaml`, which is intentionally empty.
   Prometheus already loads that file and sends alerts to Alertmanager; the
   deployment's webhook receiver is already wired in.

Create the dashboard in Grafana's UI. Prometheus does not have a rule editor;
write the alert rule in the supplied file, then run these commands from `server_1`:

```bash
docker compose run --rm --no-deps --entrypoint promtool prometheus check config /etc/prometheus/prometheus.yaml
docker compose restart prometheus
```

## Deployment

You can use docker, follow [Server 1](server_1/README.md) and [Server 2](server_2/README.md) to set the
private addresses, Grafana password, and a working Alertmanager-compatible webhook
URL. 

## Architecture

![](architecture.png)
