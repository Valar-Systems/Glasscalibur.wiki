# 3D Printing Guide

The current design is **v1.8** (2026‑11‑05). Its parts files are in the repo's
[`hardware/`](https://github.com/Valar-Systems/Glasscalibur/tree/main/hardware)
folder. Start with
[`hardware/README.md`](https://github.com/Valar-Systems/Glasscalibur/blob/main/hardware/README.md):
it lists every part with its quantity, material and process.

## What's in the folder

- **[`printed/`](https://github.com/Valar-Systems/Glasscalibur/tree/main/hardware/printed)** —
  13 parts, each as a STEP file and a binary STL file, in millimetres. They're
  made by powder‑bed printing: SLS nylon (glass‑bead filled for the motor cradle,
  the motor housing top and the bearing holder; white for the plates, the end
  cap, the mounts and the buttons), MJF PA12 for the carriage and the two gears,
  and MJF PA11 for the egress flange nut.
- **[`machined/`](https://github.com/Valar-Systems/Glasscalibur/tree/main/hardware/machined)** —
  the ram and the extension tube, as STEP files.
- **[`extrusion/`](https://github.com/Valar-Systems/Glasscalibur/tree/main/hardware/extrusion)** —
  the housing extrusion, as a STEP file.

Threads are modeled. Run a tap through them after printing.

The purchased parts (the motor, the lead screw, the bearing, rods and nuts,
screws, circuit boards, mounting tape and thermal gap filler) aren't in the
files; `hardware/README.md` lists them.

## License

The hardware design files are licensed under **CERN‑OHL‑S‑2.0** — see
[`hardware/LICENSE`](https://github.com/Valar-Systems/Glasscalibur/blob/main/hardware/LICENSE).
