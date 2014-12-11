### i.MX6 - Wandboard  uSD card

    make clean
    make wandboard_quad_defconfig
    make -j4
    dd if=u-boot.imx of=/dev/mmcblk0 bs=1k seek=1
