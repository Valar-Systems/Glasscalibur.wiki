# Firmware Updates

Glasscalibur runs [ESPHome](https://esphome.io). Once a device already has the
firmware on it, you can keep it up to date **over the air** — usually with no
computer at all.

## Easiest — update from the device (GitHub OTA)

1. Open the web UI: `http://glasscalibur-XXXXXX.local`.
2. Go to the **Diagnostics** group.
3. Press **Update Firmware (GitHub)**.

The device downloads the
[latest release](https://github.com/Valar-Systems/Glasscalibur/releases/latest)
straight from GitHub, installs it, and restarts. It needs an internet
connection. Without internet or a release, it logs an error and keeps the
running firmware.

The motor stops when an update begins, however it was started; the position is
saved at the restart.

## Manual — ESPHome CLI / dashboard

If you build from source (e.g. you changed settings in the YAML), push a new
build with ESPHome over the network:

```bash
esphome run firmware/glasscalibur.yaml
```

Pick the device's network/OTA target when prompted. You can also use the ESPHome
dashboard's **Install → Wirelessly** option.

The unit's own web page can also take a `Glasscalibur.ota.bin` upload.

## First flash (blank board)

A brand‑new chip has no firmware yet, so the **first** flash must be over **USB**
— there's nothing there to receive an OTA. Two options:

- **ESPHome CLI:** `esphome run firmware/glasscalibur.yaml` and choose the
  serial/USB port.
- **Browser:** open [web.esphome.io](https://web.esphome.io), connect over USB,
  and install `Glasscalibur.factory.bin` from a
  [release](https://github.com/Valar-Systems/Glasscalibur/releases) — no
  compiling needed.

USB powers the board for flashing but can't run the motor; the motor needs the
supplied 24 V DC adapter.

After the first USB flash, all future updates can be done over the air.

## For maintainers — cutting a release

The build/release process (bumping the version, compiling the OTA image, naming
the release assets so the **Update Firmware (GitHub)** button finds them, and
publishing the GitHub release) is documented in the firmware README:

➡️ [`firmware/README.md`](https://github.com/Valar-Systems/Glasscalibur/blob/main/firmware/README.md)
