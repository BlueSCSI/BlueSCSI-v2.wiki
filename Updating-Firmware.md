Download the latest `.bin` from the [releases page](https://github.com/BlueSCSI/BlueSCSI-v2/releases) and place it on the root of the SD Card. The next time your BlueSCSI boots up it will flash the latest release and remove the bin file. Do not power off the device when it is updating.

If you have an issue you can flash the `.uf2` file via USB. To do this hold the button on the Pico module while connecting it to the computer. It will appear to show up as a USB Drive. Download the `.uf2` file and copy it to the Pico's drive. The Pico will eject and restart. You can verify it has the new version by looking at the `log.txt`

If you're still having an issue you can use the [flash_nuke.uf2](https://github.com/dwelch67/raspberrypi-pico/blob/main/flash_nuke.uf2) to completely wipe the Pico and start over. This is usually unnecessary but easy to try if you are experiencing an odd issue.
