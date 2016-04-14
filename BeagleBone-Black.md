

make clean
make am335x_boneblack_defconfig
make -j6

dd if=MLO of=/dev/mmcblk0 bs=512 seek=256
dd if=u-boot.img of=/dev/mmcblk0 bs=512 seek=768
