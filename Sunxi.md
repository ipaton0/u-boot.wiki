###  Sunxi A10/A20 on uSD card

    make clean
    make A20-OLinuXino-Lime2_defconfig
    make -j4
    dd if=u-boot-sunxi-with-spl.bin of=/dev/mmcblk0 bs=1k seek=8
