### i.MX6 - RiotBoard uSD card

    make clean
    make riotboard_defconfig
    make -j4
    dd if=u-boot.imx of=/dev/mmcblk0 bs=1k seek=1
