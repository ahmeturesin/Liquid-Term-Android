# LiquidTerm for Android
 
A Debian and Ubuntu terminal with a glass-style interface. No root required.
 
> **Note:** 1.1.0 is still in pre-release. It is not yet known when stable versions will arrive.
 
| Version | Distributions |
| --- | --- |
| 1.0.0 | Debian 13 "Trixie" |
| 1.1.0-pre | Debian 13, Ubuntu 26.04 / 24.04 / 22.04 LTS |
 
## What's new in 1.1.0 (Pre-release)
 
- Ubuntu LTS support
- A menu to switch between distributions, each with its own persistent files
 
## Requirements
 
- Android 8.0 or later
- A 64-bit ARM (arm64) device
- An internet connection
 
## Installation
 
1. Download the APK from the [Releases](../../releases) page.
2. Allow installing from unknown sources when Android asks. Android may warn that the app targets an older version.
3. Open LiquidTerm. The selected system is downloaded on first use.
 
You are signed in as `root` automatically. Install packages with `apt update && apt install <package>`.
 
Uninstalling the app deletes all Linux files.
 
## Third-party software
 
- [PRoot (Termux fork)](https://github.com/termux/proot/tree/1a33994c295631264d272c705bc60e81a58f272e), GPL-2.0, statically linked with [talloc](https://talloc.samba.org) (LGPL-3.0) and glibc (LGPL-2.1)
- [xterm.js](https://github.com/xtermjs/xterm.js), MIT
