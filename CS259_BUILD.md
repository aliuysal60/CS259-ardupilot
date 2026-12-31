# CS259 (H743_DUAL_IMU) - ArduPilot 4.7.4-beta1-r1

Full ArduPilot source with the CS259 changes already applied. No patching is needed.
Base: ArduPilot 4.7.4-beta1 (`87818d913b`). The CS259 changes are the commits on top of it.

## Get the source

```bash
git clone --recursive https://github.com/aliuysal60/CS259-ardupilot.git
cd CS259-ardupilot
```

Use `git clone`. GitHub's "Download ZIP" leaves out the submodules, so it does not build.

## Build

Toolchain: arm-none-eabi-gcc 13.3.1 (used for the CS259 release).
Setup guide: https://ardupilot.org/dev/docs/building-setup-linux.html

```bash
./waf configure --board H743_DUAL_IMU     # or H743_DUAL_IMU-bdshot
./waf copter                              # or: ./waf plane
```

Output: `build/H743_DUAL_IMU/bin/` (`.apj` for ground stations, `_with_bl.hex` for DFU).

## Where the board settings are

- `libraries/AP_HAL_ChibiOS/hwdef/H743_DUAL_IMU/hwdef.dat` - pins, IMUs, orientations
- `libraries/AP_HAL_ChibiOS/hwdef/H743_DUAL_IMU-bdshot/` - bidirectional DShot variant

| Slot | Bus | CS | Supported IMUs |
|---|---|---|---|
| 1 | SPI1 | PC15 (BMI088 gyro: PD4) | BMI088, ICM-42688-P, ICM-45686, LSM6DSK320X, BMI270 |
| 2 | SPI4 | PE11 | ICM-42688-P, ICM-45686, LSM6DSK320X, BMI270 |

License: GPLv3, same as ArduPilot (see `COPYING.txt`).
