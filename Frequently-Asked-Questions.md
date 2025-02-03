# Frequently Asked Questions

## What boards are supported?

The list of the current supported boards are located on an external page at [https://sd-card-images.johang.se/](https://sd-card-images.johang.se/).

## Where can I download images for my specific board?

Visit the external website at [https://sd-card-images.johang.se/](https://sd-card-images.johang.se/). Selecting your board on the page will take you to a page with a variety of downloads and instructions.

## How do I use `zcat` and `dd` commands for making a Linux image on a Windows computer?

The `zcat` and `dd` commands are Linux commands. Install [Git Bash](https://git-scm.com/downloads), [MINGW64](https://www.mingw-w64.org/), or [Cygwin](https://www.cygwin.com/) which comes with a Bash/Terminal interface and some common C-libraries for Windows. From there you will be able to run the `zcat` and `dd` commands.

```
zcat boot-raspberrypi_3b.bin.gz debian-buster-arm64-XXXXXX.bin.gz > sd-card.img
dd if=sd-card.img of=/dev/sdXXX
```

## What is the password for the root user?

The root user password is defined lastly in the filename of the downloaded image. I.e. for `debian-trixie-arm64-biexe4.bin.gz` the root user password is "biexe4".

## Why isn't WiFi or Bluetooth working?

The WiFi and Bluetooth libraries are not embedded with the releases for minimalistic reasons.

## How do I connect to the internet without any WiFi networking?

Your onboard Ethernet cable adapter should be fully functioning. Plug a cable into it and the board should automatically take you online. From there you can work your way into installing additional drivers and software.