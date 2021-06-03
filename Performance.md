**Note: These numbers are wrong, they're not quite this good, I have to find a more precise way to measure this. I should have known something was wrong when Pi 4 and Pi Zero got nearly the same results...**

Compression ratio and frames per second with format RGB565 ([tests/perf.py](https://github.com/notro/gud/blob/master/tests/perf.py))

| Resolution | USB | No* |  x2 |  x4 |
|:----------:|:---:|----:|----:|----:|
|  1920x1080 | 3.0 |  21 |  25 |  45 |
|  1920x1080 | 2.0 |   7 |  12 |  23 |
|  1024x768  | 3.0 |  53 |  63 | 110 |
|  1024x768  | 2.0 |  19 |  31 |  59 |
|   800x600  | 3.0 |  82 |  99 | 161 |
|   800x600  | 2.0 |  31 |  51 |  91 |
|   640x480  | 2.0 |  51 |  88 | 149 |
|   320x240  | 1.1 |   6 |   9 |  15 |
|   240x135  | 1.1 |  14 |  23 |  37 |

(* No compression)

Source:
- [Rock Pi 4 (USB3)](https://gist.github.com/notro/80cd3687deb1cded7e068e06a1da33ab)
- [Raspberry Pi 4 (USB2)](https://gist.github.com/notro/a0f46bf7425d05ca6217a97e9b112336)
- [Raspberry Pi Zero (USB2)](https://gist.github.com/notro/9225e4c091fc9cd9fc41d74c341ac0f2)
- [Raspberry Pico 320x240 (USB1.1)](https://gist.github.com/notro/c90520c4882269b936ee1d8bc5c9b2cf)
- [Raspberry Pico 240x135 (USB1.1)](https://gist.github.com/notro/a0a2311f674626b57e7253b9b1ec5858)
