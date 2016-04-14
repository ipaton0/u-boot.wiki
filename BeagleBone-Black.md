### BeagleBone Black
http://elinux.org/Beagleboard:BeagleBoneBlack

By default the BBB boots with the following boot order eMMC/uSD/UART0/USB0 however if you hold down S2 during power-up (note, power up, not reset the state is latched at power up and will survive a reset) then the boot order changes to SPI0/uSD/USB0/UART0

<pre>
make clean
make am335x_boneblack_defconfig
make -j6

# wipe partitions and data in any FAT partition
dd if=/dev/zero of=/dev/mmcblk0 bs=1M count=100

# write u-boot in raw mode
dd if=MLO of=/dev/mmcblk0 bs=512 seek=256
dd if=u-boot.img of=/dev/mmcblk0 bs=512 seek=768
</pre>

make sure the first partition is NOT a FAT partition otherwise the boot rom will try to load MLO from the FAT partition.

Unfortunately rather than simply doing the right thing, ditching the legacy crap and switching to using only config_distro_bootcmd, the BBB stuff in u-boot tries to be backward compatible which will have unpredictable results.
