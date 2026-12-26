# LibreNMS

## Installation

1. Install and start the official **MariaDB** app.
2. Start LibreNMS. The first start creates the `librenms` database and takes
   about a minute, or more on slow hardware.
3. Open the web interface on port `8000` and create the administrator account.

There is no ingress (sidebar) support: LibreNMS does not work under a variable
URL path.

## Options

| Option | Description |
| --- | --- |
| `base_url` | URL of the web interface, for example `https://librenms.example.com`. Keep `/` without a reverse proxy. |
| `trusted_proxies` | Optional, comma-separated addresses or networks of your reverse proxies. |
| `syslog` | Receive syslog messages. Also set host port `514` in the network settings. |
| `snmp_traps` | Receive SNMP traps. Also set host port `162` in the network settings. |
| `weathermap` | Refresh the Weathermap plugin maps every 5 minutes. |
| `db_host`, `db_port`, `db_name`, `db_user`, `db_password` | Optional, to use another database server than the MariaDB app. Host, user and password only support letters, digits and `_ . , : @ % + = / ~ ^ -`. |

With `db_host`, the user needs all rights on the database, and the right to
create it if it does not exist. `db_name` also applies to the MariaDB app
(default `librenms`).

## Data and backups

The app data holds the graphs (`rrd`), the logs and `.env`. The database is in
the MariaDB app: **back up both apps together**. The key in `.env` decrypts
secrets stored in the database.

LibreNMS settings can also be set with files in `/data/config`, as in the
[official image](https://github.com/librenms/docker).

## Updates

LibreNMS is pinned to the version in `build.yaml` and never updates itself.
The files in `patches` are applied during the build, which fails if one of them
no longer fits, so an incompatible update cannot be installed.
