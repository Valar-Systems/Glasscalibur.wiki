Welcome to the **Glasscalibur** wiki.

![Glasscalibur: an aluminum housing with white end caps, the ram extended from the front end](https://github.com/Valar-Systems/Glasscalibur/raw/main/docs/images/glasscalibur.jpg)

Glasscalibur is a smart opener for horizontal‑sliding windows, and for single‑ and
double‑hung windows with one unit mounted at the center of the sash. It's built on an
**ESP32‑C6** running [ESPHome](https://esphome.io) and a **TMC2209** stepper
driver. Control it from any web browser (no app, no cloud), pair it natively
with Home Assistant, or automate it with built‑in schedules.

Use the links below — or the sidebar on the right — to find what you need.

### Build & install
1. [3D Printing](/Valar-Systems/Glasscalibur/wiki/3D-Printing-Guide) — the parts files and materials
2. [Assembly](/Valar-Systems/Glasscalibur/wiki/Assembly-Guide) — put the device together
3. [Window Installation](/Valar-Systems/Glasscalibur/wiki/Installation-Guide) — mount it on your window

### Set up & control
4. [Wi‑Fi Setup](/Valar-Systems/Glasscalibur/wiki/WiFi-Setup) — get it on your network
5. [Web UI](/Valar-Systems/Glasscalibur/wiki/Web-UI-Guide) — the browser control panel
6. [Motor & Stall Tuning](/Valar-Systems/Glasscalibur/wiki/Motor-Setup) — calibration, speed, stall detection
7. [Scheduling](/Valar-Systems/Glasscalibur/wiki/Scheduling-Guide) — fixed times or sunrise/sunset
8. [Security & Tamper](/Valar-Systems/Glasscalibur/wiki/Security-and-Tamper) — the anti‑tamper alarm

### Integrate & maintain
9. [API](/Valar-Systems/Glasscalibur/wiki/API-Guide) — HTTP/REST control
10. [Home Assistant](/Valar-Systems/Glasscalibur/wiki/Home-Assistant-Guide) — native ESPHome integration
11. [Firmware Updates](/Valar-Systems/Glasscalibur/wiki/Firmware-Updates) — over‑the‑air & manual

> Throughout these guides, `glasscalibur-XXXXXX` is your device's unique name —
> `XXXXXX` is the last three bytes of its MAC address, printed on the USB serial
> log at boot and used as both the Wi‑Fi hotspot name and the `.local` hostname.
