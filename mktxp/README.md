# MKTXP (MikroTik exporter)

Prometheus exporter for MikroTik RouterOS devices, packaged from
[MKTXP](https://github.com/akpw/mktxp).

Metrics are served on port `49090` (internal to the Supervisor network, hostname
`<repository hash>-mktxp`). Scrape them with VictoriaMetrics or Prometheus and
display them with the Grafana dashboard
[13679](https://grafana.com/grafana/dashboards/13679).
