### i.MX6 - SabreLite  
SabreLite is hard jumpered to only ever boot from SPI NOR flash and has a 2MB onboard flash device, so u-boot will usually be stored there

    make clean
    make nitrogen6q_defconfig
    make -j4
    flash_erase /dev/mtd0 0 0
    dd if=u-boot.imx of=/dev/mtd0 bs=1k seek=1

flash_erase is from mtd-utils http://www.linux-mtd.infradead.org  
You need a kernel with

    CONFIG_MTD
    CONFIG_MTD_SPI_NOR
    CONFIG_MTD_M25P80
    CONFIG_SPI
    CONFIG_SPI_IMX
to get access to /dev/mtd0  

Similar to the Riotboard, the u-boot environment is saved to this SPI flash. Make a mess of the env and you'll find yourself unable to boot.