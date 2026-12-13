# Proforge3_Klipper
Klipper config and slicer profiles for Makertech3D's ProForge 3 printer with a BigTreeTech SKR 2 board.

If you want to install Klipper on your ProForge I advise you to follow this tutorial first and then come back for the config files:
https://youtu.be/asorUZrFYE0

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

To do:
- add Enclosure Upgrade (as soon as the manual is online)
- add config for the 24V bed

## Firmware (SKR 2)

- Compile Klipper for the **STM32F407** with a **"32KiB bootloader"**. Boards shipped since late 2021
  may have an **STM32F429** instead, then compile for that one (also "32KiB bootloader").
  Check the chip on your board.
- `make flash` does not work on the SKR 2. After `make`, copy `out/klipper.bin` to an SD card,
  rename it to `firmware.bin` and restart the board with that SD card.
- The first revision of the SKR 2 has a flaw that can damage itself and other boards.
  Make sure your board is not affected before using it.

## Setup

1. Copy the three files of `SingleNozzle/` or `DualNozzle/` to your Klipper config folder.
2. Enter your MCU serial in `[mcu]`. You get it with `ls /dev/serial/by-id/`.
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
