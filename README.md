# wignix-utilities

Packages written for WigNix i586 (IBM ThinkPad 770) that have no upstream
project of their own. They are xbps-src templates under `srcpkgs/` and build
against the `i586` branch of `wignix-packages`, which carries the same files.

| package | what it is |
| --- | --- |
| `tp770-modifications` | ThinkPad 770 tuning: loads the CS4232 audio driver with its fixed resources, sets the GRUB video mode and the kernel command line (framebuffer console, APM). |
| `rtw8822b-firmware` | Firmware for the Netgear A6150 USB WiFi adapter (RTL8812BU). |
| `wignix-enroll` | Enrols a user's SSH key with the package repository. |
| `wignix-growroot` | On the first boot of a disk image, grows the root partition and filesystem to the whole drive. |
| `xf86-video-trident` | The X.org Trident driver with the 770's X configuration (depth 16, no GLX, Direct acceleration). |

## Building

Drop them into `srcpkgs/` of a `wignix-packages` checkout on the `i586`
branch and build with `./xbps-src -A x86_64 -a i586 pkg <name>`.

## Server

The setup for the machine that serves the package repository over SSH
lives in `wignix-website` (`server/` there). `wignix-enroll` below is the
client side.
