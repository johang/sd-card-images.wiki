# Frequently Asked Questions

## What boards are supported?

The list of the current supported boards are located on an external page at [https://sd-card-images.johang.se/](https://sd-card-images.johang.se/).

## Where can I download images for my specific board?

Visit the external website at [https://sd-card-images.johang.se/](https://sd-card-images.johang.se/). Selecting your board on the page will take you to a page with a variety of downloads and instructions.

## How do I use `zcat` and `dd` commands for making a Linux image on a Windows computer?

The `zcat` and `dd` commands are Linux commands. `zcat` is available for Windows using [Git Bash](https://git-scm.com/downloads), [mingw-w64](https://www.mingw-w64.org/downloads/), or [Cygwin](https://www.cygwin.com/install.html) which comes with a terminal interface and C-libraries for Windows. But the .gz archive can also be extracted using Windows File Explorer by right clicking the file and choosing Extract, or with the use of third party applications like [7zip](https://www.7-zip.org/download.html) or [WinRAR](https://www.win-rar.com/download.html).

To merge the two extracted files into one image, use the command:

```bat
copy /b boot-raspberrypi_3b.img + debian-buster-arm64-XXXXXX.img sd-card.img
```

Then use an image flasher software like [balenaEtcher](https://etcher.balena.io/) to flash the image onto a memory card.

## What is the password for the root user?

The root user password is defined lastly in the filename of the downloaded image. I.e. for `debian-trixie-arm64-biexe4.bin.gz` the root user password is "biexe4".

## Why isn't WiFi or Bluetooth working?

The WiFi and Bluetooth libraries are not embedded with the releases for minimalistic reasons.

## How do I connect to the internet without any WiFi networking?

Your onboard Ethernet cable adapter should be fully functioning. Plug a cable into it and the board should automatically take you online. From there you can work your way into installing additional drivers and software.