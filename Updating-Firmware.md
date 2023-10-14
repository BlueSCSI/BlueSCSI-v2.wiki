You can update the BlueSCSI v2 firmware via a USB cable or through the SD card.

### USB Method

Download the latest `.uf2` from the [releases page](https://github.com/BlueSCSI/BlueSCSI-v2/releases). Hold the button on the Pico module while connecting the USB cable to your computer, then release the button.

<img src="https://user-images.githubusercontent.com/79212210/215590851-fab5f598-503d-46d5-96e9-367ead1a2051.jpg" width=50%>

The Pico will appear as a USB drive labeled "RPI-RP2" and you can release the button. Copy the `.uf2` file to Pico's mounted USB drive. After the file has been copied the Pico will automatically eject and restart. You can verify it has the new version by looking at the `log.txt` on the SD card.

If you're still having an issue you can use the [flash_nuke.uf2](https://github.com/dwelch67/raspberrypi-pico/blob/main/flash_nuke.uf2) to completely wipe the Pico and start over. This is usually unnecessary but easy to try if you are experiencing an odd issue.

**Note**: There are many Power Only USBcables that will not work as they do not transmit data. If you have an issue please try a different cable.

### SD Card Method

The SD Card Method has been having issues lately, and USB Update is recommended.

Download the latest `.bin` from the [releases page](https://github.com/BlueSCSI/BlueSCSI-v2/releases) and place it on the root of a FAT or ExFAT formatted SD Card. Insert the SD card into your BlueSCSI. The next time your BlueSCSI boots up it will flash the latest release and remove the bin file. Do not power off the device while it is updating.

**Note**: If you are having issues updating via the SD Card please use the USB method above.