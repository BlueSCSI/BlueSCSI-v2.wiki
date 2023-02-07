You can create a ROM Drive by using the Pico’s flash memory to act as a read only device. This can be handy as the ROM drive is stored on the Pico and is independent of any disk images on the SD card. The ROM drive is assigned a SCSI ID and can store an image up to `1692kb` in size.

You can use a ROM drive as a small boot disk or to store a set of key applications. It is similar to an HD image, but it cannot be written to.

### Setting the ROM Drive
Locate or [download](https://mega.nz/folder/A6JgxSgC#TtGXqkmvvGmXP-AYqNYUnA) a ROM drive file and place it on the root of the SD card. Name the file `HD1.rom`, the `1` sets the SCSI ID, you can change this to any ID you wish.

Insert the SD card into the BlueSCSI v2 and connect a USB cable to provide power. The Pico's LED will flash quickly while the ROM is being programmed, this can take up to 10 seconds. In the `log.txt` on the SD card you will see a message indicating success and the original `HD1.rom` file will be renamed to `HD1.rom_loaded`. You can now delete this file from the SD card. The ROM Drive will automatically be loaded each time the BlueSCSI is powered on, regardless of any SD card inserted.

**NOTE**: MacOS does not honor the lock flag used for the ROM drive, so it will still appear as writable to the system, but will fail if you attempt to write data to it.

### Disabling the ROM Drive
To disable the ROM drive set `DisableROMDrive=1` in the `[SCSI]` section of the `bluescsi.ini` file.

### Erasing the ROM Drive
To clear the ROM drive create file on the root of the SD card called `CLEAR_ROM`. Insert the SD card into the BlueSCSI v2 and connect a USB cable to provide power. The Pico's LED will briefly flash, the `log.txt` on the SD card will be updated with the line `Cleared ROM drive`. In addition, the ROM Drive section of the log will display `ROM drive image not detected`.

### Creating a blank ROM drive file for classic Mac OS systems
These steps will instruct you on how to create a blank ROM file and how to format it for use on a classic Macintosh system. AltenativeOpen `Terminal.app` on your Mac (located under Applications > Utilities). Type `cd Documents` to change the working directory to your Documents folder. Type `dd if=/dev/zero of=ROM.hda bs=1k count=1692` to create a `ROM.hda` file in your Documents folder.

The resulting `ROM.hda` file is empty and must be formatted, you can do this on your Macintosh. Rename this to `HD10_512 ROM.hda` (the `1` sets the SCSI ID, ensure this does not conflict

### Creating a ROM drive using Disk Jockey [WIP]
You can create a ROM Drive using [Disk Jockey](https://diskjockey.onegeekarmy.eu/) version 2.5.2 or later (currently this functionality is Mac only). To do this, create a normal HD image and select the "Also include ROM drive" option. This will create an HD image file and a ROM drive file titled `HD0.rom`. You can ignore the HD image file if you don't need one. The ROM drive contains the Apple CD-ROM v.5.3.1 extension, the BlueSCSI SD Transfer utility, and the SCSI Director Pro 4.0 application.


You can either grab a pre-made image with the utilities you'd like or make one yourself in an emulator. Or name it `HD1.hda` first and load the software, then rename it to `HD1.rom` to load it into the ROM.