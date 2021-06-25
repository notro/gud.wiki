GUD USB Display
===============

```
A while back I had the idea to turn a Raspberry Pi Zero into a $5
USB to HDMI/SDTV/DPI display adapter.
```

GUD is an open [USB display protocol](https://elixir.bootlin.com/linux/v5.13-rc1/source/include/drm/gud.h).


USB VID:PID
-----------

If you sell a display based on this protocol then you need to add your own PID:VID to the [host driver](https://elixir.bootlin.com/linux/v5.13-rc1/C/ident/gud_id_table). 

[1d50:614d](https://github.com/openmoko/openmoko-usb-oui/pull/10) is reserved for the Linux gadget implementation. If you're unsure about the requirements for using this OpenMoko PID, ask on the PR: [openmoko-usb-oui/pull/10](https://github.com/openmoko/openmoko-usb-oui/pull/10).

I have used 1d50:614d in other microcontroller implementations in this repo, but that is only to show how the protocol can be implemented in a microcontroller (I don't think anyone is bothered if you use 1d50:614d for your private projects).


Drivers
-------

The host driver is in [linux-next](https://git.kernel.org/pub/scm/linux/kernel/git/next/linux-next.git/tree/drivers/gpu/drm/gud) and will be present in Linux 5.13.

The gadget driver patches are available here: https://github.com/notro/gud/tree/master/buildroot/external/board/raspberrypi/linux-patches

Branch with all patches applied to the downstream Raspberry Pi repo: https://github.com/notro/linux/tree/rpi-5.10.17-gud-v8


Images
------

There are USB device images for the [Raspberry Pi](https://github.com/notro/gud/wiki/Raspberry-Pi)


Microcontroller implementations
-------------------------------

- [Raspberry Pi Pico](https://github.com/notro/gud/tree/master/gud-pico)

- [LILYGO® TTGO T-Display-GD32](https://lore.kernel.org/dri-devel/20210124183838.GA1873250@demiurge.local/): https://github.com/hackerspace/libopencm3-gf32v-examples/commit/7ef51b31b9

- STM32F769I-DISCO (not updated to v4 yet): https://github.com/notro/gud/tree/master/STM32F769I-DISCO

- LibOpenCM3 (not updated to v4 yet): https://github.com/hackerspace/libopencm3-gf32v-examples/tree/lr/gd32v/examples/gd32v/f103/polos-alef/usb-display


Performance
-----------

The one thing that decides how useful this all is, is how smooth an experience it gives.
My hope was that it should not be noticeably laggy with ordinary office use on 1920x1080@RG16.
I'm pleased to see that it's also possible to watch youtube movies, although not in fullscreen.


Some of the main factors that affects performance:

- Display resolution

- Userspace providing damage reports ([FB_DAMAGE_CLIPS](https://www.kernel.org/doc/html/latest/gpu/drm-kms.html#fb-damage-clips) or [DRM_IOCTL_MODE_DIRTYFB](https://www.kernel.org/doc/html/latest/gpu/drm-kms.html#c.drm_atomic_helper_dirtyfb))

- Color depth ([DRM_CAP_DUMB_PREFERRED_DEPTH](https://elixir.bootlin.com/linux/latest/ident/DRM_CAP_DUMB_PREFERRED_DEPTH) = 16 if RGB565)

- How well the frames compress ([lz4](https://github.com/lz4/lz4))

- USB2 vs. USB3

- Gadget device memory bandwidth, CPU power for decompression

- (Big endian hosts will have to do byte swapping on the frames)


I've tested these:

- xorg-server on Pi4. This was nice and smooth since it uses DRM_IOCTL_MODE_DIRTYFB and honours DRM_CAP_DUMB_PREFERRED_DEPTH.

- Ubuntu 20.04 GNOME (Wayland, X didn't work) on x86. This was useable, but not so good for movies.
GNOME (mutter) doesn't look at DRM_CAP_DUMB_PREFERRED_DEPTH and doesn't set FB_DAMAGE_CLIPS on the pageflips.


I've made a short video to show what it looks like: https://youtu.be/AhGZWwUm8JU


Tearing
-------

One main factor for tearing is the size of the transfer buffer. The device announces how much it can receive (and decompress) in one transfer.
The host tries to kmalloc a buffer of this size and keeps cutting it in half until it succeeds.
The maximum size for this buffer is 4MB by default ([KMALLOC_MAX_SIZE](https://elixir.bootlin.com/linux/latest/ident/KMALLOC_MAX_SIZE)). 1920x1080@RG16 fits in 4MB.
If the update doesn't fit in this buffer (uncompressed), it will split it into multiple updates.
When showing a movie this causes a constant tearing line where the split is.

Solutions:

1. Increase CONFIG_FORCE_MAX_ZONEORDER (KMALLOC_MAX_SIZE), but it has to be done on both the host and the device
(distros probably don't want to increase this just for a usb driver).
I tried using a scatter/gather buffer ([usb_sg_init](https://elixir.bootlin.com/linux/latest/ident/usb_sg_init)) in the host to work around KMALLOC_MAX_SIZE, but that gave me bounce buffers ([swiotlb](https://elixir.bootlin.com/linux/latest/source/kernel/dma/swiotlb.c)) on Pi4 (and: swiotlb buffer is full).

2. Change the protocol and let the device know that a split frame is coming so it can decompress each part into a temporary buffer and then apply it in one go.

3. The lz4 library in the kernel has only support for the block format, not the [LZ4 Frame format](https://github.com/lz4/lz4/blob/dev/doc/lz4_Frame_format.md).
Maybe that could have helped, I don't know, I'm a noob here.

Device side tearing

Received updates are decompressed/copied into the framebuffer that's being scanned out, so tearing is possible.
Double buffering/page flipping could be used for full frames, but well behaving userspace doesn't send many of those, so very little impact.
Double buffering on all updates would require memcpy between buffers locally, hampering performance.
Maybe a Pi4 could get away with it without loosing too much performance, but a Pi Zero would certainly not ([memory bandwidth](https://magpi.raspberrypi.org/articles/raspberry-pi-specs-benchmarks)).


Misc
----

One use case for these drivers is reusing old tablets and cell phones as USB displays.

The Pi4 has two hdmi ports and I was asked if the driver supports that,
and I've concluded that it would be too much work to implement at this point.
It is possible to extend the protocol and implement it later.

I have used a Pi4 as the gadget device during development since it has much better memory bandwith ([4000 vs 200 MBps](https://magpi.raspberrypi.org/articles/raspberry-pi-specs-benchmarks)) and CPU than the Pi Zero. They both have the same gadget controller (dwc2).


History
-------

- [[PATCH 00/10] Generic USB Display driver](https://lore.kernel.org/dri-devel/20200429124830.27475-1-noralf@tronnes.org/)

- [[PATCH v2 00/10] Generic USB Display driver](https://lore.kernel.org/dri-devel/20200509141619.32970-1-noralf@tronnes.org/)

- [[PATCH v3 0/6] Generic USB Display driver](https://lore.kernel.org/dri-devel/20200529175643.46094-1-noralf@tronnes.org/)

- [[PATCH v4 0/3] Generic USB Display driver](https://lore.kernel.org/dri-devel/20210120170033.38468-1-noralf@tronnes.org/)

- [[PATCH v5 0/3] GUD USB Display driver](https://lore.kernel.org/dri-devel/20210212174609.58977-1-noralf@tronnes.org/)

- [[PATCH v6 0/3] GUD USB Display driver](https://lore.kernel.org/dri-devel/20210219121702.50964-1-noralf@tronnes.org/)

- [[PATCH v7 0/3] GUD USB Display driver](https://lore.kernel.org/dri-devel/20210305163104.30756-1-noralf@tronnes.org/)

- [[PATCH v8 0/3] GUD USB Display driver](https://lore.kernel.org/dri-devel/20210313112545.37527-1-noralf@tronnes.org/)
