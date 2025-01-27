GUD Gadget open source implementations.

## Linux

Source: https://github.com/notro/gud/tree/master/buildroot/external/linux-patches/gud_gadget

Wiki: https://github.com/notro/gud/wiki/Linux-Gadget-Driver

- [Raspberry Pi](https://github.com/notro/gud/wiki/Raspberry-Pi)

- [postmarketOS](https://gist.github.com/ZenithalHourlyRate/220186818bae434386e80c62ee1bc7bc)


## Userspace Linux

It should be possible to implement GUD in userspace using [USB FunctionFS](https://elixir.bootlin.com/linux/latest/source/drivers/usb/gadget/function/f_fs.c). The problem is that this leads to a memcpy when the USB buffer crosses from the kernel into userspace.
This will degrade performance, but since I haven't tried it I don't know how severe that is.

**05.10.2024**:  
FunctionFS has DMA-BUF support now so that makes a userspace implementation interesting. Make sure your USB gadget device driver enables [usb_gadget->sg_supported](https://elixir.bootlin.com/linux/latest/C/ident/sg_supported).

Going from userspace into the DRM buffers is no problem since they can be mmap'ed.

Rust implementation (WIP): https://github.com/samcday/gud-gadget/


## Raspberry Pi Pico

Source: https://github.com/notro/gud-pico


## ESP32

https://github.com/affbotics/esp32-usb-monitor


## Android

It would have been really cool to see old tablets and phones reused as GUD touch displays!


## Implementations not updated to the final protocol

- [LILYGO® TTGO T-Display-GD32](https://github.com/hackerspace/libopencm3-gf32v-examples/commit/7ef51b31b9) ([announcement](https://lore.kernel.org/dri-devel/20210124183838.GA1873250@demiurge.local/))

- [STM32F769I-DISCO](https://github.com/notro/gud/tree/cf690e44b36582fa0b77a63fca9d383c125ac66c/STM32F769I-DISCO)

- [LibOpenCM3](https://github.com/hackerspace/libopencm3-gf32v-examples/tree/lr/gd32v/examples/gd32v/f103/polos-alef/usb-display)
