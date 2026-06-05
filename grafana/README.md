# Fastlane Sidecar Grafana

This directory contains Grafana assets for the sidecar Prometheus endpoint at
`/prometheus/metrics`.

## Dashboard

Import `dashboards/fastlane-sidecar-dashboard.json` through Grafana's dashboard
import flow. The dashboard keeps only one variable, `DS_PROMETHEUS`, so select
the Prometheus datasource that scrapes the sidecar.

## Alert Provisioning

`provisioning/alerting/fastlane-sidecar-alerts.json` is a Grafana-managed alert
provisioning file. Copy it into Grafana's `provisioning/alerting` directory and
restart Grafana, or reload provisioning through the Grafana Admin API.

Before provisioning, set `PROMETHEUS_DATASOURCE_UID` to the UID of the
Prometheus datasource that scrapes the sidecar. The alert provisioning format
does not use dashboard variables, so the alert rules need a concrete datasource
UID.

Example:

```bash
export PROMETHEUS_DATASOURCE_UID=prometheus
```

The alert rules are linked to the dashboard with dashboard UID
`fastlane-sidecar` and the relevant panel IDs.
