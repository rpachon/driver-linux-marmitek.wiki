Welcome to the driver-linux-marmitek wiki!

# About
This is a driver for the Marmitek PC CONTROL Universal Remote User.<BR>
[manual](http://tv.manualsonline.com/manuals/mfg/marmitek/pc_control.html)

It permits to use all functionalities of the remote: 
- Mouse
- Key

# HowTo
## Hardware
After linking the remote receiver:
`$ lsusb
Bus 004 Device 003: ID 0bc7:0005 X10 Wireless Technology, Inc. Wireless Transceiver (ACPI-compliant)
`
It means that it has been correctly connected to the computer.
0bc7 is the vendor Id
0005 is the product Id

## Build
1. Download linux sources
2. Put the files in the linux Sources
3. And then build
`cd ~/src/linux-source/drivers/media/rc/keymaps
make
cd ..
make`

## Install

`cp ~/src/linux-source/drivers/media/rc/marmitek_remote.ko /lib/modules/`uname -r`/kernel/drivers/media/rc/marmitek_remote.ko
cp ~/src/linux-source/drivers/media/rc/keymaps/rc-marmitek-x10.ko /lib/modules/`uname -r`/kernel/drivers/media/rc/keymaps/rc-marmitek-x10.ko

cd /lib/modules/`uname -r`/
depmod`
