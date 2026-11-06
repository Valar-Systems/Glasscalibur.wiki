# Motor & Stall Tuning

This page covers calibration, the motion settings and the two stall detectors.
All settings are in the web UI (`http://glasscalibur-XXXXXX.local`) and persist
across reboots. The
[firmware README](https://github.com/Valar-Systems/Glasscalibur/blob/main/firmware/README.md)
has the full details.

## Auto‑Calibrate — run it once after installing

**Auto‑Calibrate** (the **Calibration** group, or 7 quick presses on the
Wi‑Fi / Calibrate button) finds the lowest motor current that moves your window
reliably and tunes both stall detectors for it.

1. It refuses to start if the unit is moving, tampered or already calibrating,
   or if the motor is above 50 °C.
2. Three short beeps, then 2 s before anything moves.
3. It closes fully, then opens starting at a low current and steps the current
   up if the window doesn't move freely, then closes again to check that current
   over the full travel.
4. On success it sets the stall thresholds and the **Vibration Threshold**,
   turns on **Vibration Stall Detection**, records the current and the speed it
   ran at, and beeps twice. A failure gives three low beeps and keeps the last
   good calibration.

**Calibration Status** shows the result. A click on Button 1, or **STOP** from
anywhere, ends a running calibration.

## Speed and the speed lock

- **Until a calibration has succeeded**, every move runs at **Fast**
  (5500 steps/s), whatever **Speed** is set to.
- **After a successful calibration**, moves run at the speed it was calibrated
  at. If you change **Speed** later, moves keep the calibrated speed and
  **Calibration Status** ends in `STALE` until you calibrate again at the new
  speed.

**Speed Lock** says when and why the running speed differs from the setting.

## Motion (the "Motion Tuning" group)

| Setting | What it does |
| --- | --- |
| **Speed** | Slow, Medium or Fast (1200, 2600 or 5500 steps/s). Calibrate again after changing it. |
| **Acceleration** | How quickly it ramps to speed (steps/s²). |
| **Motor Current** | Run current in mA, up to 600. Calibration sets it; higher current means more torque **and** more heat. |

Keeping the current modest also keeps the motor cool. Watch **Motor
Temperature** in Diagnostics:

- at 50 °C the device logs a warning and fires the **Thermal Alert** event;
- from 55 °C no new move starts (a move already under way continues);
- at 60 °C, or after 15 s without a temperature reading, a thermal lockout
  stops the motor and nothing new starts until it reads below 48 °C.
  **Thermal Lockout** in Diagnostics shows it.

**STOP** always works.

## The learned open stroke

Glasscalibur learns how far it opens on your unit. After a full close, the next
full open records where the open limit switch triggers and shows it as
**Open stroke** (mm) in Diagnostics. If calibration hasn't already taught it
(**Open stroke** still unknown), close fully, then open once.

## Stall detection

Glasscalibur has **two independent stall detectors**. A stall outside
calibration stops the motor, backs off about 8 mm and fires the **Obstruction**
event.

### 1. StallGuard (motor‑load based)

The TMC2209 driver measures the motor's load electrically and flags a stall
when the load spikes. **StallGuard Enabled** is on by default. At least one of
the two detectors always stays on: switching StallGuard off while vibration
detection is off is refused, and so is the reverse. Calibration sets
**SGTHRS (stall threshold)** and **TCOOLTHRS** in the **StallGuard (advanced)**
group; the live **SG_RESULT** and **TSTEP** readouts are there too.

### 2. Vibration stall (accelerometer based)

A backstop that uses the on‑board accelerometer: a stalled stepper shakes the
whole device, and this detector watches for that vibration. It's off until a
calibration turns it on.

- **Vibration Threshold** (in g) — set by calibration.
- **Vibration Stall Samples** — how many loud accelerometer samples (one every
  500 ms) stop the motor; the default 5 is about 2.5 s of strong vibration. Raise
  it to avoid trips from a single bump; lower it for a faster reaction.

If moves stop on a clear path, run **Auto‑Calibrate** again.

### Lifetime counters

The Diagnostics group tracks how many times each detector has tripped
(**StallGuard Trips**, **Vibration Stall Trips**) over the life of the device,
each with a reset button — handy for spotting a window that needs lubrication or
a threshold that's set too tight.
