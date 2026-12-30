# HW02 – U-Boot from source on a Raspberry Pi 5

## Scope

The task is written for the Raspberry Pi 4. My board is a Raspberry Pi 5 Model B with 8 GB of RAM, so I followed the same steps and adapted them where the Pi 5 differs. I built U-Boot v2026.07 on my PC, prepared an 8 GB SD card and started the board with it. The proof is in `serial.log`.

## Toolchain and host

- Host: x86_64 PC, Windows 11 Pro, WSL 2 with Ubuntu 24.04 LTS.
- Cross toolchain: Bootlin `aarch64--glibc--stable-2024.05-1` from lesson 1 (GCC 13.3.0), prefix `aarch64-linux-`.
- `commands.txt` repeats the build and the file collection. `build.log` is the unedited output of my own build.

## Part 1 – Building U-Boot

**Full or shallow clone (1.1).** A full clone brings the whole history. It is needed for `git log`, `git blame` or `git bisect`, or to prepare patches. A shallow clone (`--depth=1`) brings one version only and is much faster. I only build one known version, so I used a shallow clone of v2026.07, the release shown in the lecture.

**My board (1.2).** The Pi 5 is 64-bit (chip BCM2712), so I used `rpi_arm64_defconfig`. The U-Boot document `raspberrypi.rst` does not list the Pi 5, so I looked in the source code. `board/raspberrypi/rpi/rpi.c` has an entry for "5 Model B", and `arch/arm/mach-bcm283x/init.c` has a memory map for `brcm,bcm2712`.

**Toolchain (1.3).** A 64-bit board needs an ARM64 cross-compiler. I reused the one from lesson 1 instead of installing `gcc-aarch64-linux-gnu`.

**Configure and build (1.4, 1.5).** `CROSS_COMPILE=aarch64-linux-` is the prefix of the tool names, and `ARCH=arm64` is the target architecture. `O=build` puts all generated files in `build/`, so the source stays clean.

**Device tree name (1.6).** The pattern is `<chip>-rpi-<model>-<letter>.dtb`. For a Raspberry Pi 2 Model B it is `bcm2836-rpi-2-b.dtb`. For my board it is `bcm2712-rpi-5-b.dtb`. My U-Boot build did not produce that file, so I took it from the Raspberry Pi firmware repository.

## Part 2 – Boot files

**Which firmware files (2.2).** The Pi 4 needs `start4.elf` and `fixup4.dat`, but not `bootcode.bin`, because its first boot stage is in an EEPROM on the board. The name changes between models because the firmware is built for a specific chip. The Pi 5 needs none of these files, because its firmware is in the EEPROM. My card holds only five files:

- `u-boot.bin`, from my build.
- `config.txt`, written for this task.
- `bcm2712-rpi-5-b.dtb`, the hardware description passed to U-Boot.
- `overlays/disable-bt-pi5.dtbo`, the Pi 5 version of `disable-bt`.
- `overlays/bcm2712d0.dtbo`, needed only on newer Pi 5 boards. My log does not show it being loaded.

**config.txt (2.3).** `kernel=u-boot.bin` loads U-Boot in place of Linux, and `enable_uart=1` enables the console. `arm_64bit=1` is what the task asks for, although the Pi 5 always runs in 64-bit mode. On the Pi 4, the Bluetooth overlay frees the UART for the console. The Pi 5 has a separate debug UART, so there the overlay only switches Bluetooth off. I kept it to follow the task.

**SD card (2.4, 2.5).** The card has an MS-DOS partition table with one FAT32 partition. I compared checksums after copying, and all five files matched. `sdcard.txt` shows the layout and the files.

## Part 2.6 – Boot result

I used the Raspberry Pi Debug Probe on the 3-pin connector between the two micro-HDMI ports, at 115200 baud. `serial.log` shows:

- Banner: `U-Boot 2026.07 (Dec 30 2026 - 05:52:01 +0000)`. The same date is in `boot-files.txt`, so the board runs my own build.
- Board: `RPI 5 Model B (0xd04170)` with `DRAM: 8 GiB`.
- Prompt: `U-Boot>` reached. I stopped autoboot with a key press.
- `fatls` lists my files, so U-Boot can read the SD card.

## Problems solved

1. The SD card and the Debug Probe were not visible in WSL. I passed them from Windows to WSL with `usbipd`. They then appeared as `/dev/sde` and `/dev/ttyACM0`.
2. `usbipd` gave "command not found" in Ubuntu. It is a Windows program, so I ran it in PowerShell.
3. After I switched to the new branch, the folder `01-toolchain` was still there. It held only two `.o` files that Git had never tracked. I deleted them so they would not enter this commit.

## Questions (answered after more research and the follow-up live session)

1. **What is still read from the SD card, and what if an EEPROM update fails?** The EEPROM holds only the bootloader. `config.txt`, the device tree, the overlays and U-Boot or Linux come from the card. A damaged EEPROM can be repaired with a recovery SD card made in Raspberry Pi Imager.
2. **When is it necessary to format the card again?** Only if the firmware cannot read its layout or file system, or if the file system is damaged. My card was already FAT32, so it was not strictly needed. I did it because the task asks for it and it gives a clean start.
3. **Why "No ethernet found" and "No USB controllers found"?** On the Pi 5 these ports are behind the RP1 chip, connected by PCIe. I found no RP1 driver in the U-Boot v2026.07 source, so U-Boot cannot use them.
4. **What is BL31?** It is a part of Arm Trusted Firmware that runs at the highest privilege level before U-Boot. It stays in memory and offers services such as starting CPU cores and resetting the board.

## Conclusion

U-Boot v2026.07, built from source, starts on my Raspberry Pi 5 and gives a working prompt. Compared with the Pi 4, the card needs no `start*.elf` files, but it does need the correct device tree from the firmware repository.

