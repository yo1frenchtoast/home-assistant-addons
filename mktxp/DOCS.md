# MKTXP (MikroTik exporter)

## Router setup

Create a read-only API user on each router (RouterOS terminal):

```
/user group add name=mktxp_group policy=api,read
/user add name=mktxp_user group=mktxp_group password=<choose a password>
```

The API service must be enabled (`/ip service`, `api` on 8728 or `api-ssl` on 8729)
and reachable from Home Assistant.

## Options

| Option | Description |
| --- | --- |
| `routers` | List of routers: `name`, `hostname` (IP), `username`, `password`, optional `port` (default 8728, or 8729 with SSL) and `use_ssl`. |
| `verbose` | Verbose MKTXP logs. |

The `name` becomes the `routerboard_name` label of the metrics.
Router names accept letters, digits, space, `-`, `_` and `.`.

## Scraping

Add this target to your Prometheus-compatible scraper:

```
<repository hash>-mktxp:49090
```

(find the exact hostname on the app's page in the Supervisor).
