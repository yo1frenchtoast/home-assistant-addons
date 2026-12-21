# RTL-SDR TCP Server

## Utilisation

1. Brancher la clé RTL-SDR sur la machine Home Assistant.
2. Installer et démarrer l'add-on.
3. Dans le client SDR, choisir la source **RTL-TCP** avec
   `<ip-de-home-assistant>:1234`.

Les journaux de l'add-on listent les clés détectées au démarrage (`rtl_test -t`).

## Options

| Option | Défaut | Rôle |
| --- | --- | --- |
| `device` | `0` | Index ou numéro de série de la clé |
| `frequency` | `100000000` | Fréquence initiale en Hz |
| `sample_rate` | `2048000` | Taux d'échantillonnage |
| `gain` | `0` | Gain en dB, `0` = automatique |
| `ppm` | `0` | Correction d'erreur de l'oscillateur |
| `bias_tee` | `false` | Active l'alimentation bias-T |
| `buffers` | — | Nombre de tampons (`-b`) |
| `extra_args` | — | Arguments bruts passés à `rtl_tcp` |

## Limites

- **Un seul client à la fois** : c'est le fonctionnement de `rtl_tcp`.
- **Pas d'authentification ni de chiffrement** : n'exposez pas le port 1234 sur
  Internet. Pour un accès distant, passez par un VPN.
- Une clé utilisée par cet add-on n'est pas disponible pour un autre (rtl_433, etc.).
- Si les journaux affichent `usb_claim_interface error -6`, le pilote TV DVB du noyau
  tient la clé : redémarrez l'hôte après avoir débranché/rebranché la clé, ou
  signalez-le, car la blacklist de `dvb_usb_rtl28xxu` dépend de l'hôte.
