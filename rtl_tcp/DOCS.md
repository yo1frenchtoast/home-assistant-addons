# RTL-SDR TCP Server

## Usage

1. Plug the RTL-SDR dongle into the Home Assistant machine.
2. Install and start the add-on.
3. In your SDR client, select the **RTL-TCP** source and connect to
   `<home-assistant-ip>:1234`.

On startup, the add-on log lists the detected devices (`rtl_test -t`).

## Options

| Option | Default | Purpose |
| --- | --- | --- |
| `device` | `0` | Device index or serial number |
| `frequency` | `100000000` | Initial frequency in Hz |
| `sample_rate` | `2048000` | Sample rate |
| `gain` | `0` | Gain in dB, `0` = automatic |
| `ppm` | `0` | Oscillator frequency correction |
| `bias_tee` | `false` | Enable bias-T power |
| `buffers` | — | Number of buffers (`-b`) |
| `extra_args` | — | Raw arguments passed to `rtl_tcp` |

## Limitations

- **One client at a time**: this is how `rtl_tcp` works.
- **No authentication or encryption**: do not expose port 1234 to the Internet.
  Use a VPN for remote access.
- A dongle used by this add-on is not available to another one (rtl_433, etc.).
- If the log shows `usb_claim_interface error -6`, the kernel's DVB TV driver has
  claimed the dongle: unplug/replug it and restart the host. Blacklisting
  `dvb_usb_rtl28xxu` depends on the host.
