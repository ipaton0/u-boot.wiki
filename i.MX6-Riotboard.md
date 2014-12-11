### i.MX6 - RiotBoard
http://www.riotboard.org  
The Riotboard can be configured via dip switches to boot from any of eMMC, uSD or full size SD. The same u-boot can be used on all devices. Be warned, if you run 'saveenv' from the u-boot shell then this will be saved onto eMMC and will affect boot from ALL possible devices.

    make clean
    make riotboard_defconfig
    make -j4
    dd if=u-boot.imx of=/dev/mmcblk0 bs=1k seek=1
