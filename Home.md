Welcome to the buildroot-revyos wiki!

Buildroot creates toolchain and Linux rootfs for various CPU/ISA/boards.

Buildroot-revyos is a fork that is customized with kernel, u-boot from SoC vendor T-Head. It is capable of building a working Linux for LicheePi 4A, a SBC that is powered by T-Head C910, a RISC-V based CPU core.

Usage:
    
    $ make licheepi_4a_defconfig
    $ make -j16
    $ ls output/images/

    ***** **** **** ******