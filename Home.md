Welcome to the buildroot-revyos wiki!

Buildroot creates toolchain and Linux rootfs for various CPU/ISA/boards.

Buildroot-revyos is a fork that is customized with kernel, u-boot from SoC vendor T-Head. It is capable of building a working Linux for LicheePi 4A, a SBC that is powered by T-Head C910, a RISC-V based CPU core.

Usage:

```
$ make licheepi_4a_defconfig
$ make -j16
$
$ ls output/images/ -l
total 53280
-rw-r--r-- 1 zhenxi zhenxi 25210880 Jun 21 15:49 Image
-rwxr-xr-x 1 zhenxi zhenxi    69198 Jun 21 15:49 light-lpi4a.dtb
-rw-r--r-- 1 zhenxi zhenxi 62914560 Jun 21 15:49 rootfs.ext2
lrwxrwxrwx 1 zhenxi zhenxi       11 Jun 21 15:49 rootfs.ext4 -> rootfs.ext2
-rw-r--r-- 1 zhenxi zhenxi 14704640 Jun 21 15:49 rootfs.tar
-rw-r--r-- 1 zhenxi zhenxi   957648 Jun 21 15:43 u-boot-with-spl.bin
-rwxr-xr-x 1 zhenxi zhenxi   765136 Jun 21 15:43 u-boot.bin
```
