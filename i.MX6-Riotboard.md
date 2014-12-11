### i.MX6 - RiotBoard
http://www.riotboard.org  
The Riotboard can be configured via dip switches to boot from any of eMMC, uSD or full size SD. The same u-boot can be used on all devices. 

    make clean
    make riotboard_defconfig
    make -j4
    dd if=u-boot.imx of=/dev/mmcblk0 bs=1k seek=1

Be warned, if you run 'saveenv' from the u-boot shell then this will be saved onto eMMC and will affect boot from ALL possible devices. If you make a mess of the env this can easily leave the board unbootable and trying to boot from a different SD card won't help.  

###Dip switch settings for boot location as follows  

#### Serial Download (USB OTG port with [imx_usb_loader](https://github.com/boundarydevices/imx_usb_loader) at the other end)

Switch|D1|D2|D3|D4|D5|D6|D7|D8
---|---|---|---|---|---|---|---|---
SW1|Off|On
<br>
#### Full Size SD - J6 Bottom

Switch|D1|D2|D3|D4|D5|D6|D7|D8
---|---|---|---|---|---|---|---|---
SW1|On|Off|On|Off|Off|On|Off|On
<br>
#### Micro SD - J7 Top

Switch|D1|D2|D3|D4|D5|D6|D7|D8
---|---|---|---|---|---|---|---|---
SW1|On|Off|On|Off|Off|On|On|Off
<br>
#### eMMC

Switch|D1|D2|D3|D4|D5|D6|D7|D8
---|---|---|---|---|---|---|---|---
SW1|On|Off|On|On|Off|On|On|On
