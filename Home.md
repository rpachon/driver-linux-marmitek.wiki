Welcome to the driver-linux-marmitek wiki!

# About
This is a driver for the Marmitek PC CONTROL Universal Remote User.<BR>
[manual](http://tv.manualsonline.com/manuals/mfg/marmitek/pc_control.html)

It permits to use all functionalities of the remote: <BR>
- Mouse<BR>
- Key<BR>

# HowTo
## Hardware
After plugging the remote receiver: <BR>
`$ lsusb`<BR>
`Bus 004 Device 003: ID 0bc7:0005 X10 Wireless Technology, Inc. Wireless Transceiver (ACPI-compliant)`<BR>
<BR>
It means that it has been correctly connected to the computer.<BR>
0bc7 is the vendor Id<BR>
0005 is the product Id<BR>

The problem is that this couple 0bc7:0005 is known in linux and module ati_remote will be automatically loaded. But it seems that marmitek has implemented a different communication protocol regarding the key. Indeed mouse part of the remote should work with the ati_remote module.

## Build
1. Download linux sources. (said that they are in ~/linux-source)<BR>
2. Put the files in the linux Sources. (drivers/media/rc/keymaps & drivers/media/rc)<BR>
3. And then build<BR>
`cd ~/linux-source/drivers/media/rc/keymaps`<BR>
`make`<BR>
`cd ..`<BR>
`make`<BR>

You should now have 2 new files:<BR>
* ~/linux-source/drivers/media/rc/marmitek_remote.ko
* ~/linux-source/drivers/media/rc/keymaps/rc-marmitek-x10.ko

## Install
Firstly you will have to install the new module: <BR>
`export LINUX_VER=uname -r`<BR>
`cp ~/linux-source/drivers/media/rc/marmitek_remote.ko /lib/modules/$LINUX_VER/kernel/drivers/media/rc/marmitek_remote.ko`<BR>
`cp ~/linux-source/drivers/media/rc/keymaps/rc-marmitek-x10.ko /lib/modules/$LINUX_VER/kernel/drivers/media/rc/keymaps/rc-marmitek-x10.ko`<BR>
<BR>
`cd /lib/modules/$LINUX_VER/`<BR>
`depmod`<BR>

Then you will have to blacklist the ati_remote module. Because it will be loaded for the 0bc7:0005 couple.<BR>
create a file /etc/modprobe.d/blacklist-ati_remote.conf: <BR>
`blacklist ati_remote`<BR>
`blacklist rc-ati-x10`<BR>
<BR>
Now Restart and enjoy!