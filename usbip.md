USB over IP
-----------


Server:
```
sudo apt install usbip
sudo modprobe usbip-vudc

sudo usbipd -D --device

$ sudo lsof -i -P -n | grep usbip
usbipd     794  root    4u  IPv4  18017      0t0  TCP *:3240 (LISTEN)
usbipd     794  root    5u  IPv6  18018      0t0  TCP *:3240 (LISTEN)
```

Client:
```
$ sudo modprobe vhci-hcd

$ sudo usbip list -r pi4d.local
Exportable USB devices
======================
 - pi4d.local
usbip-vudc.0: OpenMoko, Inc. : unknown product (1d50:6150)
           : /sys/devices/platform/usbip-vudc.0
           : (Defined at Interface level) (00/00/00)

$ sudo usbip attach -r pi4d.local -b usbip-vudc.0

$ sudo usbip port
Imported USB devices
====================
Port 00: <Port in Use> at High Speed(480Mbps)
       OpenMoko, Inc. : unknown product (1d50:6150)
       3-1 -> usbip://pi4d.local:3240/usbip-vudc.0
           -> remote bus/dev 000/000

$ sudo usbip detach -p 0
usbip: info: Port 0 is now detached!
```

Refs:
- https://www.kernel.org/doc/readme/tools-usb-usbip-README
- https://wiki.archlinux.org/index.php/USB/IP
- https://derushadigital.com/other%20projects/2019/02/19/RPi-USBIP-ZWave.html
