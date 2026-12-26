# LibreNMS

Network monitoring with SNMP auto-discovery, graphs and alerting, packaged from
the official [LibreNMS](https://www.librenms.org) container image.

One app runs everything the official setup splits across several containers: web
interface, dispatcher (polling, discovery, alerting), Redis, and optionally
syslog and SNMP traps. The database is stored in the MariaDB app.

It also adds one thing to LibreNMS: wireless metrics (clients, frequency,
average signal) for MikroTik devices that use the RouterOS 7 `wifi` package.
