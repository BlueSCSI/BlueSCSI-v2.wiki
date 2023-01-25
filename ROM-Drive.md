You can store an image up to `1692kb` in the Pico's flash memory as a read only device. To do this, name the file on the SD card `HD1.rom` (for SCSI ID 1, or any ID you wish). The Pico's LED will flash quickly while the ROM is being programmed. In the `log.txt` you will see a message indicating success and the file will be renamed to  `HD1.rom_loaded`. You can now delete the file and the ROM will be loaded each time.

You can either grab a pre-made image with the utilities you'd like or make one yourself in an emulator. Or name it `HD1.hda` first and load the software, then rename it to `HD1.rom` to load it into the ROM.

**NOTE**: MacOS does not honor the lock flag so it will still appear as writable but fail if you attempt to write to it.

To disable the ROM drive set `DisableROMDrive=1` in the `[SCSI]` section of the `bluescsi.ini` file.

To clear the ROM drive create file on the root of the SD card called `CLEAR_ROM`.