BlueSCSI Toolbox is a set of utilities that interact with a BlueSCSI. It requires BlueSCSI firmware [v2023.10.12 or later](https://github.com/BlueSCSI/BlueSCSI-v2/releases).

# Platforms

## Retro Systems

* [Classic Macintosh](#Classic-Macintosh)
* [Amiga](#amiga)
* [Atari](#atari)
* [DOS](#dos)
* [Windows](#windows)
* [Linux & IRIX](#linux--irix)
* [FM Towns](#fm-towns)
* [Web](#front-panel)
* [BeOS](#beos)
* [[Apple IIgs GS/OS]](#gsos)

## Emulators
### Macintosh

> [!NOTE] 
> As of 1.1.0 beta 1 of the BlueSCSI Macintosh Toolbox app works in popular emulators as well for transferring files to and from the emulated machine to the host.

* [SnowEMU](https://snowemu.com/)
* [DingusPPC](https://github.com/mihaip/dingusppc) (In Progress)
* [MAME](https://wiki.mamedev.org)

## In Progress

* [NeXT](#next)

# Classic Macintosh
## Download

You can download the BlueSCSI toolbox from [bluescsi.com/toolbox](https://bluescsi.com/toolbox)

## Utilities

### Transfer Utility
![BlueSCSI SD Transfer Tool Screen](https://github.com/BlueSCSI/BlueSCSI-v2/assets/79212210/6b8e3858-64a5-48d5-be96-fd6427cb76c5)

This utility allows you to transfer files to and from your SD card to and from your Mac. 

* The `shared` folder on the root of the SD card is created automatically by BlueSCSI when needed. You can also create it manually.
* Use your modern computer and place files in the `shared` folder of your SD card. You can try this with files downloaded from such sites as [macintoshgarden.org](https://macintoshgarden.org/)
* Use the Transfer Utility to copy them to your vintage computer.
* To transfer files from your Mac to the SD card go to `File -> Upload`

### CD Switcher
![BlueSCSI CD Changer Screen](https://github.com/BlueSCSI/BlueSCSI-v2/assets/79212210/4a821888-cb14-49a8-bb68-f9b856e5b9e8)

This utility allows you eject and insert another CD. Place up to 100 images in a folder called `CD3` (where 3 is the SCSI ID you wish to use) on the root of your SD card. When clicking "Switch" it will eject the old CD and mount the new one.

### Wi-Fi Desk Accessory
![bluescsi-connected-364x90](https://github.com/BlueSCSI/BlueSCSI-v2/assets/79212210/665059d8-a1f5-411b-89c1-5f305094a251)

Allows you to quickly configure the WiFi interface from the Mac OS when using a Pico-W board and DaynaPORT SCSI/Link emulation. Works under System 6 or 7.

[https://jcs.org/bluescsi](https://jcs.org/bluescsi)

# Amiga

## Toolbox Apps

### BlueSCSI-toolbox-Amiga via @paulroberthill

Supports CD changer, and SD file transfer.

<https://github.com/paulroberthill/BlueSCSI-toolbox-Amiga/releases/tag/v1.2c>

<https://github.com/paulroberthill/BlueSCSI-toolbox-Amiga>

### toolbox via dlundqvist

<https://github.com/dlundqvist/toolbox>

## WiFi

Amiga can also use BlueSCSI's WiFi feature - it is actively being worked on and you can grab the latest beta from <https://github.com/RobSmithDev/daynaport-amiga/releases/tag/release>

via @RobSmithDev

# Atari

## WiFi

BlueSCSI Wi-Fi DA: a Wi-Fi status and control Desk Accessory for BlueSCSI (Atari ST version) Written by Thorsten Otto <https://github.com/th-otto/wifi_da>

# DOS

Requires BlueSCSI firmware v2024.05.21 or newer. Supports CD changer, and SD file transfer. 

The **Adaptec EZ-SCSI 4.01 drivers work best** providing full ASPI layer compatibility.

NOTE: If using EZ-SCSI 5.0 or newer (for Ultra 2 or Ultra 3 cards especially), you must install Windows 3.1/3.11, the 386 Enhanced drivers, start Windows, and launch an MS-DOS prompt to use the toolbox utility. Later versions of the Adaptec drivers lack the full ASPI compatibility required.

A pre-installed and configured DOS SCSI image is available from our [BlueSCSI Images](BlueSCSI-Images#pc) page.

<https://github.com/nielsmh/escsitoolbox/releases>

via @nielsmh

# Windows
The pre-installed and configured DOS SCSI image available from our [BlueSCSI Images](BlueSCSI-Images#pc) page already has Windows 3.11 installed and compatible drives for most of Adaptec's SCSI card range. If setting up Windows 3.1/3.11 yourself, installing the 386 Enhanced 32-bit drivers included with EZ-SCSI 4.0 or newer is recommended.

For Windows 95, NT 4.0 or newer, the native drivers work without any additional requirements.

# NeXT

Please follow along here

<https://tinkerdifferent.com/threads/bluescsi-toolbox-next-edition.3536/>

# Linux & IRIX

<https://github.com/SonnyJim/bstoolbox>

# FM Towns

<https://github.com/lecariboumasque/fmtownscdmenu> 

# Front Panel

[[Front Panel]]

# BeOS

BlueSCSI tool for BeOS R5 <https://github.com/jeremysrand/BeBlue/releases/tag/v1.0>

# GSOS

For the Apple IIgs on GS/OS <https://github.com/antoinevignau/source/commits/main/scsi2/disks>