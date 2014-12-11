### i.MX6 - Wandboard  uSD card
http://www.wandboard.org  
The Wandboard boots from the uSD card on the SOM. The boot device is configured by soldered down resistors. Look for the October 17 2013 blog post on their homepage for how to change it.

    make clean
    make wandboard_quad_defconfig
    make -j4
    dd if=u-boot.imx of=/dev/mmcblk0 bs=1k seek=1
