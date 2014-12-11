###  Sunxi A10/A20
http://linux-sunxi.org/  
This mostly just works for OLinuXino, Cubieboards, Banana Pi etc. just use the correct defconfig when building u-boot

    make clean
    make A20-OLinuXino-Lime2_defconfig
    make -j4
    dd if=u-boot-sunxi-with-spl.bin of=/dev/mmcblk0 bs=1k seek=8
