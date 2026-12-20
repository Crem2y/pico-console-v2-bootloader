# Pico Console V2 Bootloader

![Front view](doc/front.jpg)

[![Version](https://img.shields.io/github/v/release/Crem2y/pico-console-v2-bootloader?label=version&logo=github&color=blue)](https://github.com/Crem2y/pico-console-v2-bootloader/releases/latest)
[![Build test](https://github.com/Crem2y/pico-console-v2-bootloader/actions/workflows/build_test.yml/badge.svg)](https://github.com/Crem2y/pico-console-v2-bootloader/actions/workflows/build_test.yml)

The bootloader firmware for [Pico Console V2](https://github.com/Crem2y/pico-console-v2), a custom-built handheld console platform based on a multi-MCU architecture.

Running on the main RP2350A microcontroller, the bootloader manages the startup process and enables multiple application firmware images to coexist in separate flash partitions.

This allows users to switch between different applications without reflashing the entire firmware.

The bootloader is maintained and versioned independently of the main, southbridge, and application firmware

## Boot Behavior

Automatically boots the firmware in partition 1 by default.

Holding START + SELECT during startup opens the boot selection menu.

The menu allows users to select and boot firmware from the available partitions.

## Partition Layout
- See [partition.json](pico_console_v2_boot/partition.json) for details.
- Total flash size: 2 MiB

| Partition | Size | Description |
|---|---|---|
| 0 | 256 KiB | Bootloader |
| 1 | 512 KiB | Application 0 |
| 2 | 512 KiB | Application 1 |
| 3 | 512 KiB | Application 2 |
| - | 256 KiB | Unallocated |

### Boot Menu

| Menu | Description |
|---|---|
| System Info | Hardware and firmware information, build dates, support flags, and bridge connection status |
| Boot to partition 1 | Boot firmware from partition 1 |
| Boot to partition 2 | Boot firmware from partition 2 |
| Boot to partition 3 | Boot firmware from partition 3 |
| Boot to bootrom | Enter BOOTSEL mode |

### Menu Controls

- **Up / Down (D-pad or left joystick):** Navigate the menu.
- **A / START:** Select the highlighted menu item.
- **SELECT + START:** Return to the main menu. (`System info` only)

## Requirements
### Hardware
- [rp2350a_main_board](https://github.com/Crem2y/rp2350a_main_board) - `v1.1.0` or later
- [pico-console-v2-pcb](https://github.com/Crem2y/pico-console-v2-pcb) - `v2.0.0` or later
### Firmware
- [pico-console-v2-sb](https://github.com/Crem2y/pico-console-v2-sb) - `v1.0.00` or later

## How to build & upload firmware

1. Install CMake (at least version 3.13), Python 3, and a GCC cross compiler
```bash
sudo apt install cmake python3 build-essential gcc-arm-none-eabi libnewlib-arm-none-eabi libstdc++-arm-none-eabi-newlib
```
2. Clone this repository with submodules:
```bash
git clone --recurse-submodules https://github.com/Crem2y/pico-console-v2-bootloader.git
```
3. Launch the build script:
```bash
./pico_build.sh
```
4. Press the reset button twice to enter BOOTSEL mode.

5. Upload the generated `.uf2` file to your board.
    - if you already installed [picotool](https://github.com/raspberrypi/picotool), use this.
```bash
./pico_upload.sh
```

6. (Optional) Launch the clean script to remove build artifacts:
```bash
./pico_clean.sh
```

### How to upload application firmware
- You MUST need [picotool](https://github.com/raspberrypi/picotool) to flash partition.
- partition num :
    - `0` : Bootloader (Don't use this)
    - `1` - `3` : Partition 1 - 3
```bash
picotool load {Firmware (ex. firmware.uf2)} --partition {partition num}
```

---

## License
- This project is licensed under the MIT License.  
- See [LICENSE](./LICENSE) for details.

### Third-party components
- Thank you to the many open-source contributors.
- See the `third_party_licenses/` directory for full details.
