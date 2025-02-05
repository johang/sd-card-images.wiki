## What boards are supported?

The list of the current supported boards are located on an external page at [https://sd-card-images.johang.se/](https://sd-card-images.johang.se/).

## Where can I download images for my specific board?

Visit the external website at [https://sd-card-images.johang.se/](https://sd-card-images.johang.se/). Selecting your board on the page will take you to a page with a variety of downloads and instructions.

## How do I get around an error saying the `wget` command isn't found on my computer?

Just grab the file using any download tool you prefer. Try using curl, which is more commonly preinstalled on machines:

```bash
curl -O https://dl.sd-card-images.johang.se/debians/YYYY-MM-DD/debian-buster-arm64-XXXXXX.img.bin.gz
```

Otherwise install wget using your package manager.

Debian based Linux systems:
```bash
apt install wget
```

RHEL based Linux systems:
```bash
yum install wget
```

## How do I use `zcat` and `dd` commands for making a Linux image on a Windows computer?

The `zcat` and `dd` commands are Linux commands. `zcat` is available for Windows using [Git Bash](https://git-scm.com/downloads), [mingw-w64](https://www.mingw-w64.org/downloads/), [Cygwin](https://www.cygwin.com/install.html), or [MSYS2](https://www.msys2.org/) which comes with a command line interface and C-libraries for Windows. But you can also extract the images using third party compression applications like [7zip](https://www.7-zip.org/download.html) or [WinRAR](https://www.win-rar.com/download.html).

Using PowerShell:

```PowerShell
# Download SD Card Images
Invoke-WebRequest -Uri "https://dl.sd-card-images.johang.se/boots/2025-02-01/boot-raspberrypi_4b.bin.gz" -OutFile "boot-raspberrypi_4b.bin.gz"
Invoke-WebRequest -Uri "https://dl.sd-card-images.johang.se/debians/2025-02-03/debian-bullseye-arm64-XXXXXX.bin.gz" -OutFile "debian-bullseye-arm64-XXXXXX.bin.gz"

# Install 7-Zip (if not already)
sudo winget install "7-Zip"

# Extract Files Using 7-Zip
"%ProgramFiles%\7-Zip\7z.exe" e "boot-raspberrypi_4b.bin.gz"
"%ProgramFiles%\7-Zip\7z.exe" e "debian-bullseye-arm64-XXXXXX.img.bin.gz"

# Merge Extracted Files Into New SD Card Image
Get-Content "tmp.img" | Set-Content "sd-card.img"
Get-Content "ext4.img" | Add-Content "sd-card.img"
```

Then use an image flasher software like [balenaEtcher](https://etcher.balena.io/) to flash the image onto a memory card.

```PowerShell
# Install balenaEtcher (if not already)
sudo winget install balenaEtcher
```

## What is the password for the root user?

The root user password is defined lastly in the filename of the downloaded image. I.e. for `debian-trixie-arm64-biexe4.bin.gz` the root user password is "biexe4".

## Why isn't WiFi or Bluetooth working?

The WiFi and Bluetooth libraries are not embedded with the releases for minimalistic reasons.

Find out which expected firmware files that failed to load with this command:

```bash
sudo dmesg | grep firmware
```

## How do I connect to the internet without any WiFi networking?

Your onboard Ethernet cable adapter should be fully functioning. Plug a cable into it and the board should automatically take you online. From there you can work your way into installing additional drivers and software.

## How do I backup my system to a new image file?

The `dd` command also work for creating images. Assuming the storage drive is `/dev/mmcblk1`, then type the following command:

```bash
sudo dd if=/dev/mmcblk1 bs=4M status=progress | gzip > /path/to/backup.img.gz
```