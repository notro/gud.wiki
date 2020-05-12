```
A while back I had the idea to turn a Raspberry Pi Zero into a $5
USB to HDMI/SDTV/DSI/DPI display adapter.

This series adds a USB host driver and a device/gadget driver to achieve
that.
```

- [[PATCH 00/10] Generic USB Display driver](https://lore.kernel.org/dri-devel/20200429124830.27475-1-noralf@tronnes.org/)

- [[PATCH v2 00/10] Generic USB Display driver](https://lore.kernel.org/dri-devel/20200509141619.32970-1-noralf@tronnes.org/)

Version 1 of the patchset based on the downstream Raspberry Pi repo is available here (graphics support for Pi4 is missing in mainline, patches are on the ML):

https://github.com/notro/linux/tree/gud_drm-1
