# PA_CAL configuration and usage

`PA_CAL` is a Klipper macro that prints the "lines" style pressure advance
test. This page describes how to run it and how to tune it.

## Running the test

Run the macro from the Klipper console (or a G-code command). It accepts
optional parameters:

```
PA_CAL BED=100 EXTRUDER=240 PA_START=0.0 PA_STOP=0.1 PA_STEPS=20 NOZZLE=0.4
```

Running `PA_CAL` with no parameters uses the values stored in
`saved_variables.cfg`, plus the nozzle diameter from your `printer.cfg`.

Available parameters, each overriding the matching saved variable:

| Parameter | Overrides |
|---|---|
| `BED` | `pa_bed_temp` |
| `CHAMBER` | `pa_chamber_temp` |
| `EXTRUDER` | `pa_extruder_temp` |
| `PA_START` | `pa_start` |
| `PA_STOP` | `pa_stop` |
| `PA_STEPS` | `pa_steps` |
| `NOZZLE` | nozzle diameter (default: the `nozzle_diameter` of your extruder) |

After the test finishes, read the result the way the macro itself tells you:

> Pick your best line and use the printed value.

Each test line is printed with its pressure advance value; pick the straightest
line and use the value printed next to it.

## Configuration file

The install script creates `saved_variables.cfg` in your Klipper config
directory and adds a `[save_variables]` section to `printer.cfg` pointing at
it, so the macro can read these defaults. Edit `saved_variables.cfg` to tune
the test to your machine — every value below can be changed:

```ini
[Variables]
pa_extruder_temp  =  215              ; default extruder temperature
pa_bed_temp       =   60              ; default bed temperature
pa_chamber_temp   =    0              ; default chamber temperature (0 to disable)
pa_layer_height   =    0.30 ;mm       ; pa test layer height
pa_start          =    0.0            ; starting pressure advance value to test (typically 0)
pa_stop           =    0.1            ; ending pressure advance value to test (0.1 for direct drive, 1.0+ for bowden)
pa_steps          =   20              ; number of test lines to draw
pa_between_lines  =    5    ;mm       ; distance between vertical lines in mm (recommended 5mm minimum)
pa_move_speed     =  300    ;mm/sec   ; free movement speed in mm/min
pa_slow_length    =   20    ;mm       ; slow line segment length (2x per line)
pa_slow_speed     =   20    ;mm/sec   ; slow segment printing speed
pa_fast_length    =   40    ;mm       ; fast line segment length 
pa_fast_speed     =  120    ;mm/sec   ; fast segment printing speed
pa_retract_speed  =   30    ;mm/sec   ; retraction speed
pa_retract_dist   =    0.4  ;mm       ; retraction distance (0 to disable)
pa_z_speed        =   10    ;mm/sec   ; z movement speed
pa_accel          = 3000    ;mm/sec^2 ; printer acceleration speed
pa_accel_to_decel = 1500    ;mm/sec^2 ; printer accel_to_decel speed (typically half of acceleraton speed)
pa_line_ratio     =    1.125          ; line width ratio to nozzle diameter (recommended between 1.05 to 1.25)
pa_extrude_ratio  =    0.94           ; filament extrusion ratio (aka flow rate, 1 if unsure)
pa_bold_extrude   =    1.1            ; extrusion multiplier for bold lines, such as the frame or underline
pa_enable_frame   =    1              ; print the vertical "frame" lines (1 for "yes" or 0 for "no")
pa_enable_markers =    1              ; print vertical frame markers at the speed changes
pa_marker_length  =   10    ;mm       ; length of markers
pa_print_values   =    1              ; print the pa values after each line
pa_print_height   =    4    ;mm       ; font size of printed numbers.
pa_draw_underline =    1              ; draw an underline to connect all printed numbers together for easier removal
pa_underline_overlap = 0.25           ; overlap between numbers and their underline, to ensure solid adhesion
pa_precision      =   "%.3f"          ; format string to describe decimal point precision
```

If you already have a `saved_variables.cfg` when you run the install script,
the new variables are merged into it without overwriting your existing values.

## What the install script does

`./install-pa_cal.sh` must be run as your normal (non-root) user. By default
it works on `~/klipper_config`; pass `-k <path>` to point it at a different
Klipper config directory. It:

1. Links `src/pa_cal.cfg` into your Klipper config directory as `pa_cal.cfg`
2. Adds `[update_manager pa_cal]` to `moonraker.conf` (if not already present)
3. Adds `[save_variables]` to `printer.cfg` and creates or merges
   `saved_variables.cfg`
4. Adds `[include pa_cal.cfg]` to `printer.cfg` (if not already present)
5. Restarts Moonraker and Klipper
