### i.MX6 - RiotBoard
http://www.riotboard.org  
The Riotboard can be configured via dip switches to boot from any of eMMC, uSD or full size SD. The same u-boot can be used on all devices. 

    make clean
    make riotboard_defconfig
    make -j4
    dd if=u-boot.imx of=/dev/mmcblk0 bs=1k seek=1

Be warned, if you run 'saveenv' from the u-boot shell then this will be saved onto eMMC and will affect boot from ALL possible devices. If you make a mess of the env this can easily leave the board unbootable and trying to boot from a different SD card won't help.