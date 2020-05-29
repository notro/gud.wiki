## Raspberry Pi Zero image

This image is built using buildroot and the kernel is based on [drm-misc-next](https://cgit.freedesktop.org/drm/drm-misc/tree/) which is currently at 5.7-rc1. I will make the buildroot source available later.
The board need external power in order to work.

I have added a hack so that it only advertises RGB565. This is to speed up GNOME Wayland which ignores DRM_CAP_DUMB_PREFERRED_DEPTH.
The kernel should not fixup userspace, hence this will-not-be-merged hack.
Disable this by removing ```gud_drm_gadget.force_rg16``` from /boot/cmdline.txt.

Image: [2020-05-29-raspbian-buster-lite-gud.zip](http://tronnes.org/downloads/2020-05-29-raspbian-buster-lite-gud.zip) ([How to install](https://www.raspberrypi.org/documentation/installation/installing-images/))

There's a serial console on the GPIO header and on the USB interface (to give easy access to kernel log should it be necessary to check for driver errors, username: root, no password).

I will make the source public when I've had time to look at this BR2_EXTERNAL thing.


### Issues

- The boot logo stays until connected.

- The Pi's don't detect USB unplug, but will notice it when plugged in again. Downstream PR/discussion: [usb/dwc2: Set correct state on gadget disconnect](https://github.com/raspberrypi/linux/pull/3151)


## Raspberry Pi 4 image

Mainline doesn't have support for Pi4 graphics yet, so I've made an image based on Raspbian with a kernel based on the downstream Raspberry Pi repo (rpi-5.6.y).
The DRM subsystem is changing rapidly so cherry-picking many commits from drm-misc-next makes this a brittle kernel.
It works for USB display purposes at least (vd3 is broken, but it's not needed).
The image sets up the Pi4 a USB display adapter (host driver is also included, also supports Pi Zero).
The board needs external power in order to work. This means powering through the header (or use USB over IP and a network cable).

It has the same RGB565 hack as the other image, but it's not enabled.

On first poweron there are two reboots: first to expand fs, then to make fs read-only.

There's a console attached to the serial USB interface (username: pi, password: raspberry).

Image: [2020-02-13-raspbian-buster-lite-gud-v3.zip](http://tronnes.org/downloads/2020-02-13-raspbian-buster-lite-gud-v3.zip) ([How to install](https://www.raspberrypi.org/documentation/installation/installing-images/))


Issues:

- Rebooting with USB connected often prevents reboot, unplugging sets it going.


### Read-only fs

The filesystems are mounted read-only with an overlay fs on top. Use raspi-config to change.

```
$ mount
overlay on / type overlay (rw,noatime,lowerdir=/lower,upperdir=/upper/data,workdir=/upper/work)
/dev/mmcblk0p1 on /boot type vfat (ro,relatime,fmask=0022,dmask=0022,codepage=437,iocharset=ascii,shortname=mixed,errors=remount-ro)

$ sudo raspi-config
    7 Advanced Options     Configure advanced settings
    AB Overlay FS        Enable/Disable read-only file system

```

### Create image

These are my notes for creating the image, done on a Pi4.

Dependencies
```
sudo apt-get update
sudo apt-get install -y systemd-container zerofree zip
```

Mount USB stick
```
sudo mkdir /media/usb
sudo chown -R pi:pi /media/usb
sudo mount /dev/sda1 /media/usb -o uid=pi,gid=pi
mkdir /media/usb/rpi-image

```

Unpack image and mount partitions
```
cd /media/usb/rpi-image
cp ~/work/tmp/2020-02-13-raspbian-buster-lite.zip .

export IMAGE=2020-02-13-raspbian-buster-lite
export GUD_IMAGE=$IMAGE-gud-v3

unzip $IMAGE.zip
mv $IMAGE.img $GUD_IMAGE.img

#  # didn't give partitions under /dev/loop*
#  pi@pi4:/media/usb/rpi-image $ sudo losetup --show -P -f $IMAGE.img
#  /dev/loop0
#  pi@pi4:/media/usb/rpi-image $ ls /dev/loop0*
#  /dev/loop0

#  # didn't give partitions under /dev/loop*
#  sudo kpartx -sva $IMAGE.img
#  add map loop0p1 (254:0): 0 524288 linear 7:0 8192
#  add map loop0p2 (254:1): 0 3080192 linear 7:0 532480

sudo partx -av $GUD_IMAGE.img

sudo mkdir -p /mnt/raspbian
sudo mount -v /dev/loop0p2 /mnt/raspbian
sudo mount -v /dev/loop0p1 /mnt/raspbian/boot

```

Copy in kernel built on another machine
```
sudo cp ~/work/tinydrm.gud.image/workdir/archive.tar.gz /mnt/raspbian/root/

```

Fire up a container
```
sudo systemd-nspawn --directory=/mnt/raspbian

```

Customise image
```
# Make room
rm -rf /lib/modules/*

# Install kernels
mkdir rpi-build-archive
tar zxvf archive.tar.gz -C rpi-build-archive
UPDATE_SELF=0 SKIP_BACKUP=1 SKIP_REPODELETE=0 WANT_PI4=1 SKIP_DOWNLOAD=1 SKIP_WARNING=1 FW_REPOLOCAL=rpi-build-archive rpi-update
rm archive.tar.gz

# Enable ssh server
touch /boot/ssh

# Use mainline driver instead of dwc_otg
echo "dtoverlay=dwc2" >> /boot/config.txt

# Use kms driver on Zero
sed /boot/config.txt -i -e "s/^#dtoverlay=vc4-fkms-v3d/dtoverlay=vc4-kms-v3d/g"

# Set a hostname so I can easily ssh into it: pi-gud.local
raspi-config nonint do_hostname "pi-gud"

# Ensure stable DRM device number (we don't need v3d)
echo "blacklist v3d" >> /etc/modprobe.d/raspi-blacklist.conf

# Needed for composite gadget
echo libcomposite >> /etc/modules

# Gadget creation script (source in the next section)
nano /usr/bin/display-gadget
chmod +x /usr/bin/display-gadget

# Current systemd is 241, this came in 242:
# units: add usb-gadget target
# https://github.com/systemd/systemd/commit/2c633a821eb81b1ce7fcca5e23bbbe41f44be77f.patch
systemctl --version
wget -O /lib/systemd/system/usb-gadget.target https://raw.githubusercontent.com/systemd/systemd/master/units/usb-gadget.target
sed -i '/LABEL/iSUBSYSTEM=="udc", ACTION=="add", TAG+="systemd", ENV{SYSTEMD_WANTS}+="usb-gadget.target"' /lib/udev/rules.d/99-systemd.rules

# systemd service
nano /etc/systemd/system/usb-gadget.service
[Unit]
Description=Load Generic USB Display gadget
Requires=sys-kernel-config.mount
After=sys-kernel-config.mount

[Service]
ExecStart=/usr/bin/display-gadget start
RemainAfterExit=yes
ExecStop=/usr/bin/display-gadget stop
Type=simple

[Install]
WantedBy=usb-gadget.target


systemctl enable usb-gadget.service
systemctl enable getty@ttyGS0.service


# Enable read only filesystems
# update-initramfs gave:
# W: Couldn't identify type of root file system for fsck hook
# Use a one time service to do it

nano /etc/systemd/system/one-time-fs-ro.service
[Unit]
Description=Set fs read-only
#ConditionFirstBoot=yes

[Service]
Type=oneshot
ExecStart=/bin/systemctl disable one-time-fs-ro.service
ExecStart=/usr/bin/raspi-config nonint enable_overlayfs
ExecStart=/usr/bin/raspi-config nonint enable_bootro
ExecStart=/sbin/reboot

[Install]
WantedBy=multi-user.target


systemctl enable one-time-fs-ro.service

# fs is now ro:
# https://fossies.org/linux/misc/ltsp-20.04.tar.gz/ltsp-20.04/ltsp/client/init/55-systemd.sh
# Silence dmesg: Failed to open system journal: Operation not supported
# Cap journal to 1M
sed -e "s|[^[alpha]]*Storage=.*|Storage=volatile|" \
    -e "s|[^[alpha]]*RuntimeMaxUse=.*|RuntimeMaxUse=1M|" \
    -e "s|[^[alpha]]*ForwardToSyslog=.*|ForwardToSyslog=no|" \
    -i "/etc/systemd/journald.conf"

# pi@pi-gud:~ $ systemctl status dphys-swapfile.service
#
# Feb 13 16:10:38 pi-gud dphys-swapfile[437]: want /var/swap=100MByte, checking existing: keeping it
# Feb 13 16:10:39 pi-gud dphys-swapfile[517]: swapon: /var/swap: swapon failed: Invalid argument
# Feb 13 16:10:33 pi-gud systemd[1]: Starting dphys-swapfile - set up, mount/unmount, and delete a swap file...
# Feb 13 16:10:34 pi-gud systemd[1]: dphys-swapfile.service: Main process exited, code=exited, status=255/EXCEPTION
# Feb 13 16:10:34 pi-gud systemd[1]: dphys-swapfile.service: Failed with result 'exit-code'.
# Feb 13 16:10:34 pi-gud systemd[1]: Failed to start dphys-swapfile - set up, mount/unmount, and delete a swap file.


logout

```

Unmount, shrink, zip
```
sudo umount -v /mnt/raspbian/{boot,}

sudo e2fsck -f /dev/loop0p2
sudo zerofree -v /dev/loop0p2

sudo partx -d /dev/loop0
sudo losetup -d /dev/loop0

zip $GUD_IMAGE.zip $GUD_IMAGE.img
cp $GUD_IMAGE.zip ~/work/tmp/

cd && sudo umount /media/usb

```

/usr/bin/display-gadget
```
#!/bin/bash

cd /sys/kernel/config/usb_gadget

if [ -z "$1" ]; then
	echo "Missing start/stop argument"
	exit 1

elif [ "$1" = "start" ]; then
	mkdir g1
	cd g1

	echo 0x1d50 > idVendor
	echo 0x614d > idProduct

	mkdir strings/0x409
	#echo "XXX" > strings/0x409/manufacturer
	echo "Pi Display Gadget" > strings/0x409/product

	mkdir configs/c.1

	# Serial
	mkdir functions/acm.usb0

	mkdir functions/gud_drm.0
	echo 0 > functions/gud_drm.0/drm_dev

	ln -s functions/acm.usb0/ configs/c.1/
	ln -s functions/gud_drm.0/ configs/c.1/

	echo $(ls /sys/class/udc | cut -f1 | head -n1) > UDC

elif [ "$1" = "stop" ]; then
	if [ -d "g1" ]; then
		cd g1
		echo > UDC 2> /dev/null
		find configs/c.1/ -maxdepth 1 -type l -delete
		rmdir configs/c.1
		rmdir functions/*
		rmdir strings/0x409
		cd ..
		rmdir g1
	fi
else
	echo "Unknown argument ${1}"
	exit 1
fi

```
