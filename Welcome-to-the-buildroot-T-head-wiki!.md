# Buildroot for Lichee Pi 4A

Buildroot creates toolchain and Linux rootfs for various CPU/ISA/boards.

Buildroot-T-head is a fork that is customized with kernel, u-boot from SoC vendor T-Head. It is capable of building a working Linux for LicheePi 4A, a SBC that is powered by T-Head RISC-V SoC.

![screenshot](https://pbs.twimg.com/media/FzevvlmWYAUNAKK?format=jpg)

Usage:

```
$ make licheepi_4a_defconfig
$ make -j16
$
$ ls output/images/
boot.ext4       fw_dynamic.elf  fw_jump.elf  light-lpi4a.dtb  rootfs.ext4  u-boot.bin
fw_dynamic.bin  fw_jump.bin     Image        rootfs.ext2      rootfs.tar   u-boot-with-spl.bin
```

Flash to the board:

```
# fastboot flash ram u-boot-with-spl.bin
# fastboot reboot
# sleep 10
# fastboot flash uboot u-boot-with-spl.bin
# fastboot flash boot boot.ext4
# fastboot flash root rootfs.ext2
```

## The upstream components that are used in this project are below:

|Component|Project URL|
|---|---|
|binutils|https://github.com/T-head-Semi/binutils-gdb.git|
|kernel|https://github.com/revyos/th1520-linux-kernel.git|
|u-boot|https://github.com/revyos/thead-u-boot.git|
|opensbi|https://github.com/revyos/thead-opensbi|

_Reference: https://github.com/sipeed/LicheePi4A/blob/pre-view/.gitmodules_

## Enable Onboard WiFi

The WiFi driver (rtw88-8723ds) requests a firmware binary file from rootfs, therefor can not be built into the kernel. After the system is up, run the following command to set it up.

```
# modprobe rtw88_8723ds
# wpa_passphrase MY_SSID MY_PASSWORD > wpa.conf
# wpa_supplicant -i wlan0 -c wpa.conf &
# udhcpc -i wlan0
```
![WiFi](https://pbs.twimg.com/media/GWAa-3IXAAAWJr8?format=png&name=900x900)