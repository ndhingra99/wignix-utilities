# wignix-utilities

Packages written for WigNix that have no upstream project of their own.
They are xbps-src templates under `srcpkgs/` and build against a WigNix
`void-packages` tree (see `wignix-packages`).

## Packages

| package | what it is |
| --- | --- |
| `wignix-display` | Configures displays as they are plugged in, plus a headless output. |
| `wignix-enroll` | Enrols a user's SSH key with the package repository. |
| `wignix-fan` | ThinkPad fan guard: full speed from 82 °C until it drops under 70 °C. |
| `wignix-helium-extras` | Policy, flags and page rules for the Helium browser. |
| `wignix-vnc` | VNC mirror of the X display, headless capable, off by default. |
| `wmaker-desktop` | Window Maker session defaults shipped with the desktop. |
| `sandy-sysctl`, `ivy-sysctl`, `tiger-sysctl` | sysctl and module-load defaults for the W520, the Mac Pro 6,1 and the X1 Nano (one per machine). |

## Machine packages

One package is selected at install time from the machine's DMI:

| package | machine |
| --- | --- |
| `w520-modifications` | ThinkPad W520 (Quadro 2000M on nouveau). |
| `macpro2013-modifications` | Mac Pro 6,1 (FirePro on amdgpu, BCM4360 WiFi). |

The X1 Nano has its own disc (branch `tiger` of `wignix-mklive`), which
installs its package directly:

| package | machine |
| --- | --- |
| `x1nano-modifications` | ThinkPad X1 Nano Gen 1 (Iris Xe, with the `linux-tiger` kernel). |

## Building

These are xbps-src templates. Drop them into `srcpkgs/` of a
`wignix-packages` checkout and build with `./xbps-src pkg <name>`.

## Split out

Two packages that used to live here have their own repositories, because
they carry real source rather than configuration:

- `wignix-record` — https://github.com/ndhingra99/wignix-record
- `wignix-installer` — https://github.com/ndhingra99/wignix-installer

## Server

The setup for the machine that serves the package repository over SSH
lives in `wignix-website` (`server/` there). `wignix-enroll` below is the
client side.
