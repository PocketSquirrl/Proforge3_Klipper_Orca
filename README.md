# Proforge3_Klipper
Klipper config and slicer profiles for Makertech3D's ProForge 3 printer with a BigTreeTech SKR 2 board.

The config assumes you have wired the printer EXACTLY how it's done in the manual.

## Contents

| Folder | Content |
|---|---|
| `Klipper/SingleNozzle/` | `printer.cfg`, `macros.cfg`, `variables.cfg` for the single nozzle printer |
| `Klipper/DualNozzle/` | the same for the dual nozzle setup (DSH with servo arm `DSH_Servo_Arm_V2`) |
| `Orca/` | OrcaSlicer profiles (machine, process, filament) for single and dual |

Implemented upgrades:
- Mic-6 bed
- Dual nozzle (DSH) with servo tool change
- Enclosure fan (`Enclosure_Fan` on PB5, on during prints)

Not implemented:
- 24V bed

## Installation

These steps use MainsailOS, which already contains Klipper, Moonraker, Mainsail and moonraker-timelapse.

### 1. Install MainsailOS on the Raspberry Pi

1. Start the [Raspberry Pi Imager](https://www.raspberrypi.com/software/) and choose
   **Other specific-purpose OS → 3D printing → Mainsail OS** (the version for your Pi).
2. In the OS customisation set hostname, user name and password, Wi-Fi (or use a LAN cable,
   which is more reliable) and enable SSH.
3. Flash the SD card, put it into the Pi and boot it. After a few minutes Mainsail is available
   at `http://<hostname>.local` (e.g. `http://mainsailos.local`).

### 2. Build the Klipper firmware for the SKR 2

The firmware must match the Klipper version on the Pi, so build it on the Pi itself instead of
using a prebuilt `firmware.bin`.

1. Connect via SSH: `ssh <user>@<hostname>.local`
2. ```
   cd ~/klipper
   make menuconfig
   ```
   Set:
   - Enable extra low-level configuration options
   - Micro-controller Architecture: **STMicroelectronics STM32**
   - Processor model: **STM32F407** (boards shipped since late 2021 may have an **STM32F429**,
     check the large chip on the board)
   - Bootloader offset: **32KiB bootloader** (should be default)
   - Clock Reference: **8 MHz crystal** (should be default)
   - Communication interface: **USB (on PA11/PA12)** (should be default)

   Save with `Q` → `Y`.
3. ```
   make clean
   make
   ```
   The firmware is now in `~/klipper/out/klipper.bin`.

### 3. Flash the SKR 2

`make flash` does not work on the SKR 2. Use the SD card instead:

1. Copy `out/klipper.bin` to your computer (e.g. with `scp` or WinSCP) and from there onto an
   empty, FAT32 formatted micro SD card. Rename it to **`firmware.bin`**.
2. Switch the printer off, insert the card into the SKR 2 and switch it on. Wait about a minute.
3. If the file on the card has been renamed to `FIRMWARE.CUR`, flashing worked.

The first revision of the SKR 2 has a flaw that can damage itself and other boards.
Make sure your board is not affected before using it.

### 4. Find the MCU serial

Connect the SKR 2 to the Pi via USB and run on the Pi:
```
ls /dev/serial/by-id/
```
The output looks like `usb-Klipper_stm32f407xx_XXXXXXXXXXXXXXXXXXXXXXXX-if00`.
Enter the full path in `[mcu]` → `serial:` of `printer.cfg`.

## Setup

1. In Mainsail open **Machine** and upload the three files of `SingleNozzle/` or `DualNozzle/`
   to the config folder (replace the existing `printer.cfg`).
2. Enter your MCU serial in `[mcu]` (see above).
3. The config uses a web interface that runs on Moonraker. Depending on what you use:
   - **Mainsail / Fluidd:** nothing to change. `mainsail.cfg` (or the Fluidd equivalent) and
     `timelapse.cfg` (moonraker-timelapse) are included at the top of `printer.cfg`.
   - **OctoPrint / OctoPi (OctoKlipper):**
     - replace `[include mainsail.cfg]` with
       ```
       [pause_resume]
       [display_status]
       ```
       `PAUSE`/`RESUME` and the idle timeout need `[pause_resume]`.
     - remove `[include timelapse.cfg]`
     - adjust the paths of `[virtual_sdcard]` and `[save_variables]` to your installation
       (they point to `~/printer_data/...`, the Moonraker/KIAUH layout).
4. Restart Klipper and run the calibration below.

After a Klipper update (Mainsail → Machine → Update Manager) the web interface may report
"MCU Protocol error". Then build and flash the firmware again (steps 2 and 3).

## Slicer

The slicer only calls `START_PRINT` and `END_PRINT`; heating, homing, bed mesh and the purge line are done by the macros.

### OrcaSlicer

Import the profiles from `Orca/` (machine, process, filament). Start and end G-code are already set.

- Single: `START_PRINT EXTRUDER_TEMP=... BED_TEMP=...`
- Dual: additionally `TOOL=` (first tool) and `BOTH_TOOLS_USED=` (preheats the second nozzle).
  The tool change G-code lifts Z, moves in front of the bed and heats the next nozzle before `T0`/`T1`.
  Ooze prevention, preheating and the prime tower are set in the process profile.

### Cura

Start G-code (single):
```
START_PRINT EXTRUDER_TEMP={material_print_temperature_layer_0} BED_TEMP={material_bed_temperature_layer_0}
```
Start G-code (dual):
```
START_PRINT EXTRUDER_TEMP={material_print_temperature_layer_0, initial_extruder_nr} BED_TEMP={material_bed_temperature_layer_0} TOOL={initial_extruder_nr}
```
Cura has no variable for "both nozzles used", so the second nozzle is only heated at the first tool change.

End G-code:
```
END_PRINT
```

Timelapse (moonraker-timelapse): Cura has no layer change G-code in the machine settings, so add it
via **Extensions → Post Processing → Modify G-Code → Add a script → Insert at layer change** and set
**G-code to insert** to (keep **When to insert** at *Before layer change*):
```
TIMELAPSE_TAKE_FRAME
```
Leave this out if `[include timelapse.cfg]` was removed (e.g. on OctoPrint), otherwise Klipper reports `Unknown command` at every layer.

## Calibration

The extruder values in `variables.cfg` override the values in `printer.cfg`. They are applied
at Klipper start or with `APPLY_EXTRUDER_VARS`. Note: `SAVE_VARIABLE` rewrites `variables.cfg`
and removes its comments.

### Z offset (probe)

`z_offset` in `[probe]` is set to `0`, so the nozzle stays above the bed until it is calibrated.
Calibrate it before the first print.

> **Heat the bed and the nozzle to print temperature first!** Bed and nozzle expand when heated,
> so a Z offset calibrated cold is off by several hundredths of a millimeter. Also remove any
> filament residue from the nozzle tip.

1. Heat up and wait until both temperatures are reached (example values for PLA):
   ```
   M190 S60
   M109 S210
   ```
   Wait a few more minutes after that so the bed is evenly warm.
2. Home all axes: `G28`
3. Start the calibration: `PROBE_CALIBRATE`. The bed is probed, then the nozzle moves over the probed spot.
4. Put a sheet of paper under the nozzle and lower it with `TESTZ Z=-0.1` (finer: `Z=-0.025`,
   up again with a positive value) until the paper drags slightly when you move it.
   Mainsail and Fluidd show buttons for this during the calibration.
5. `ACCEPT`, then `SAVE_CONFIG`. The value is stored in the `SAVE_CONFIG` block at the end of
   `printer.cfg`, and the `z_offset` line in `[probe]` is commented out.

Fine-tuning during a print: adjust the first layer with babystepping in the web interface
(or `SET_GCODE_OFFSET Z_ADJUST=-0.02 MOVE=1`), then run `Z_OFFSET_APPLY_PROBE` and `SAVE_CONFIG`
after the print to take over the change.

Dual nozzle: calibrate with T0 active. There is no separate Z offset for T1, so both nozzles must be
mounted at the same height (check with a sheet of paper under both nozzles).

### Rotation distance (extruder steps)

1. Mark the filament 120 mm below the filament sensor.
2. Heat the nozzle and extrude 100 mm: `M83`, then `G1 E100 F60` (or via the web interface).
3. Measure the distance between the filament sensor and the mark.
4. New value = current `rotation_distance` × (120 − measured distance) / 100
5. Enter it in `variables.cfg` (`extruder_rotation_distance`, for dual also `extruder1_rotation_distance`).

### Pressure advance

Calibrate with a test print (e.g. the [Klipper pressure advance tuning](https://www.klipper3d.org/Pressure_Advance.html)
or the OrcaSlicer calibration) and enter the value in `variables.cfg`.

### PID (nozzle and bed)

```
PID_CALIBRATE HEATER=extruder TARGET=210
PID_CALIBRATE HEATER=heater_bed TARGET=60
SAVE_CONFIG
```
For dual also `HEATER=extruder1`. The values are stored in the `SAVE_CONFIG` block at the end of `printer.cfg`.
If there are no PID values for the bed there, uncomment `control: watermark` in `[heater_bed]`,
otherwise Klipper will not start.

### Input shaper

The frequencies in `[input_shaper]` are example values from a reference printer and must be
recalibrated for each printer, see
[Klipper resonance compensation](https://www.klipper3d.org/Resonance_Compensation.html).

### Dual nozzle: servo and offset

- **Servo angles** (`t0_servo_angle`, `t1_servo_angle`): test new values in small steps with
  `ARM_POSITION A=...` to make sure the arm moves freely. The angles apply to the pulse widths
  0.0004 / 0.0024 s in `[servo extruder]`.
- **T1 offset** (`t1_offset_x`, `t1_offset_y`): `SET_GCODE_OFFSET` in Klipper has the opposite sign of
  Marlin's `HOTEND_OFFSET` (Marlin 28.00 → Klipper -28.0). Check with a test print: both nozzles
  must print at the same spot.

## Background

### Thermistor (`Makertech_HT`)

The custom thermistor curve was checked against Marlin's thermistor table 560 (single and dual firmware, 4.7k pullup):
the deviation is about -9 to +3 K between 100 and 360 °C. At 400 °C Klipper reads about 11 K too high,
so it shuts down slightly earlier.

### Parameter reference

All config options are described in the [Klipper Config Reference](https://www.klipper3d.org/Config_Reference.html).
