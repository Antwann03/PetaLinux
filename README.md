# Embedded Linux on the Zybo Z7-10 with PetaLinux 2023.1

## Overview

A custom embedded Linux system for the Digilent Zybo Z7-10 (Zynq-7000), built with AMD PetaLinux 2023.1 and booted from a microSD card. Linux controls an AXI GPIO block in the FPGA fabric to drive the board's four user LEDs.

**Tools:** Vivado 2023.1, PetaLinux 2023.1, Ubuntu 22.04 (VMware VM)

## Design Summary

- Hardware: Zynq Processing System plus an AXI GPIO connected to the 4 user LEDs (LD0–LD3) at 0x4120_0000, exported from Vivado as an `.xsa` with the bitstream
- Linux: PetaLinux project built from the `.xsa`, with the console on UART1 (115200) and an EXT4 root filesystem on the SD card
- Boot chain: FSBL, then the bitstream, then U-Boot, then the kernel, then the root filesystem
- GPIO: the AXI GPIO appears in Linux as `gpiochip1020` (GPIOs 1020–1023)

## Verification and Results

**Successful build:**
![PetaLinux build](antonio_anzora_jr_build.png)

**Generated boot images:**
![Output images](antonio_anzora_jr_output_images.png)

**Linux booting on the Zybo:**
![Boot and login](antonio_anzora_jr_boot.png)

**LEDs controlled from Linux:**
![LED control](antonio_anzora_jr_leds.png)

Each LED is switched by writing to its GPIO, for example:
```bash
echo 1 > /sys/class/gpio/gpio1020/value   # LD0 on
```

All four LEDs responded as expected, confirming the path from the FPGA hardware through the device tree to the Linux GPIO driver.

## Known Issues and Limitations

- Broken recipe sources: the cracklib and bmap-tools downloads fail in PetaLinux 2023.1 because their repositories renamed `master` to `main`. Fixed with `.bbappend` overrides.
- Long first build: the first build took several hours(nearly 4 hours) in the VM. Rebuilds take minutes.
- No real-time clock: the board's date resets on every boot.
- Legacy GPIO interface: uses sysfs GPIO, which newer systems replace with `libgpiod`.
- Reflashing: the SD card must be reflashed after every rebuild.

## References
- ece520L_fall26_lab6_petalinux.pdf