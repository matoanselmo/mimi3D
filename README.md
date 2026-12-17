# Mimi3D

<img src="mimi.jpeg" alt="Mimi3D, current progress" width="300">

## About

This printer has an interesting story. It is a recycling project I took from a discarded (broken) 3D printer, a Makerbase kit from 2018. My motivation was to learn CAD and 3D printing, as well as basic engineering.

## Specs

| Component | Part |
| --- | --- |
| Host | Mellow Fly Pi Lite |
| MCU | Mellow Fly DP5 |
| Toolboard | BTT EBB42 |

## Mechanics

- Dual belted Z axis
- Linear rails on Y axis
- Custom X gantry on MGN12H rails (heavily WIP)

## Configuration

Klipper config lives in [`config/`](config/):

- `printer.cfg`: entry point, includes the folders below. Tuned values (PID, `z_offset`, bed mesh, input shaper) are in its `SAVE_CONFIG` block.
- `hardware/`: what the machine is (MCU, axes, extruder, bed, fans, LEDs, display, accelerometers).
- `macros/`: what the machine does (homing, print start/end, calibration, filament, tuning). Shared tunables are in `macros/_settings.cfg`.

`mainsail.cfg` and `timelapse.cfg` are included by `printer.cfg` but are not part of this repo.

## Status

Work in progress.

## Roadmap

More coming soon™.
