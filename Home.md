Welcome to the driver-linux-marmitek wiki!

# About
This is a driver for the Marmitek PC CONTROL Universal Remote User.<BR>
[manual](http://tv.manualsonline.com/manuals/mfg/marmitek/pc_control.html)<BR>

The PC remote works with the wireless X10 USB receiver (CM21A). The remote sends wireless RF signals to the CM21A receiver which is connected to your PC's USB port.<BR>

This driver will make your remote to be recognized without installing/using LIRC.<BR>

It permits to use all functionalities of the remote: <BR>
- Mouse<BR>
- Key<BR>

# HowTo
## Hardware
After plugging the remote receiver: <BR>
```ksh
$ lsusb
Bus 004 Device 003: ID 0bc7:0005 X10 Wireless Technology, Inc. Wireless Transceiver (ACPI-compliant)
```
It means that it has been correctly connected to the computer.<BR>
**0bc7** is the vendor Id<BR>
**0005** is the product Id<BR>

The problem is that this couple 0bc7:0005 is known in linux and module ati_remote will be automatically loaded. But it seems that marmitek has implemented a different communication protocol regarding the key (or ati_remote module is wrong). Indeed mouse part of the remote should work with the ati_remote module.<BR>

Mouse is managed by the ati_remote module but other keys are not managed.<BR>
In order to get the code sent by the remote you have to:<BR>
```bash
demsg -w
```
and by pressing keys on the remote we get for example (key 1):<BR>
```bash
[12366.589472] usb 1-5.2: Weird data, len=5 20 ee 11 82 7d 20 ...
[12366.701467] usb 1-5.2: Weird data, len=5 20 ee 11 82 7d 20 ...
```
Then key 2:<BR>
```bash
[12659.323772] usb 1-5.2: Weird data, len=5 20 ee 11 42 bd 20 ...
[12659.522852] usb 1-5.2: Weird data, len=5 20 ee 11 42 bd 20 ...
````
The first line is for key down and the second one for key up.<BR>
What we can say here is that each key is coded on 5 bytes. The first three bytes are always 0x20 0xEE 0x11. And then 0x82 0x7D are the key code sent to the kernel.<BR>
Some checks can be make as: <BR>
0xEE + 0x11 = 0xFF<BR>
and the sum of 2 bytes of the key code must be 0xFF too.<BR>
The goal now is to map these keycodes to a known key KEY_KP1.<BR>
<BR>
It is what this driver do.<BR>

## Key Mapping
You can modify the file rc-marmitek-x10.c in order to adapt to your own keymapping.<BR>
This one is specially done for Kodi with a fr layout.<BR>

## Build
1. Download linux sources. (said that they are in ~/linux-source)<BR>
2. Put the files in the linux Sources. (drivers/media/rc/keymaps & drivers/media/rc & /include/media)<BR>
3. And then build<BR>
```bash
cd ~/linux-source/drivers/media/rc/keymaps
make
cd ..
make
```
You should now have 2 new files:<BR>
* ~/linux-source/drivers/media/rc/marmitek_remote.ko
* ~/linux-source/drivers/media/rc/keymaps/rc-marmitek-x10.ko

## Install
Firstly you will have to install the new module: <BR>
```bash
export LINUX_VER=uname -r
cp ~/linux-source/drivers/media/rc/marmitek_remote.ko /lib/modules/$LINUX_VER/kernel/drivers/media/rc/marmitek_remote.ko
cp ~/linux-source/drivers/media/rc/keymaps/rc-marmitek-x10.ko /lib/modules/$LINUX_VER/kernel/drivers/media/rc/keymaps/rc-marmitek-x10.ko
cd /lib/modules/$LINUX_VER/
depmod
```
Then you will have to blacklist the ati_remote module. Because it will be loaded for the 0bc7:0005 couple.<BR>
create a file /etc/modprobe.d/blacklist-ati_remote.conf: <BR>
```bash
blacklist ati_remote
blacklist rc-ati-x10
```
Now Restart and enjoy!