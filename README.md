# Kingroon KP3S Pro firmware

Marlin for the original KP3S Pro with a KingRoon KP3 v1.3 board, a GD32F303VET6 MCU, and no bed probe.

## Build

Install [Task](https://taskfile.dev/) and [uv](https://docs.astral.sh/uv/).
The first build needs internet access to download Marlin and the toolchain.

Run `task build` from the repository root. A successful build writes `build/Robin_nano.bin`. Run `task --list` for other commands.

## Releases

Use `YYYY-MM-DD` for release tags. Push one tag at a time. GitHub Actions publishes `Robin_nano.bin` on the [Releases page](https://github.com/velikodniy/kp3s-pro-marlin/releases).

## Install

Updating the firmware can reset printer settings and erase the bed mesh.

1. Copy `build/Robin_nano.bin` to the root of a FAT32-formatted microSD card without renaming it.
2. Turn off the printer, insert the card, then turn the printer back on.
3. Leave the printer on until Marlin starts. Calibrate the touchscreen if prompted.
4. Before homing, check that the endstops respond and that the cold nozzle and bed read near room temperature.
5. If the mesh was lost, preheat the bed and nozzle manually. Wait for the temperatures to stabilize, then clean the nozzle. Select *Probe and Level* → *Level Bed*, measure all 25 points, then select *Store Settings*.

## Configure

Edit [`config/kp3s-pro.ini`](config/kp3s-pro.ini) and run `task build` again. The build applies your settings to the upstream defaults in `config/Configuration.h` and `config/Configuration_adv.h`.

## Upgrade Marlin

1. Set `MARLIN_TAG` in [`Taskfile.yml`](Taskfile.yml) to the new [Marlin release tag](https://github.com/MarlinFirmware/Marlin/releases).
2. Replace both headers in `config/` with `Configuration.h` and `Configuration_adv.h` from `config/examples/Kingroon/KP3S_Pro/` in the [matching Configurations release](https://github.com/MarlinFirmware/Configurations/tags).
3. If `build/Marlin/` exists, save any local edits there, restore the generated headers with Git, then fetch and check out the new tag in that directory.
4. Run `task build`. If the checkout is missing, Task clones the selected release.
