GUD USB Display
===============

```
A while back I had the idea to turn a Raspberry Pi Zero into a $5
USB to HDMI/SDTV/DPI display adapter.
```

GUD is an open [USB display protocol](https://elixir.bootlin.com/linux/v5.13-rc1/source/include/drm/gud.h).

A video to show how it performs with a Raspberry Pi Gadget: https://youtu.be/AhGZWwUm8JU


USB VID:PID
-----------

If you sell a display based on this protocol then you need to add your own PID:VID to the [host driver](https://elixir.bootlin.com/linux/v5.13-rc1/C/ident/gud_id_table). 

[1d50:614d](https://github.com/openmoko/openmoko-usb-oui/pull/10) is reserved for the Linux gadget implementation. If you're unsure about the requirements for using this OpenMoko PID, ask on the PR: [openmoko-usb-oui/pull/10](https://github.com/openmoko/openmoko-usb-oui/pull/10).

I have used 1d50:614d in other microcontroller implementations in this repo, but that is only to show how the protocol can be implemented in a microcontroller (I don't think anyone is bothered if you use 1d50:614d for your private projects).


Images
------

There are USB device images for the [Raspberry Pi](https://github.com/notro/gud/wiki/Raspberry-Pi)


Misc
----

One use case for these drivers is reusing old tablets and cell phones as USB displays.

The Pi4 has two hdmi ports and I was asked if the driver supports that,
and I've concluded that it would be too much work to implement at this point.
It is possible to extend the protocol and implement it later.

I have used a Pi4 as the gadget device during development since it has much better memory bandwith ([4000 vs 200 MBps](https://magpi.raspberrypi.org/articles/raspberry-pi-specs-benchmarks)) and CPU than the Pi Zero. They both have the same gadget controller (dwc2).
