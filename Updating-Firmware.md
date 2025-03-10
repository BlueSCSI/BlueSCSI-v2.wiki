You can easily update the BlueSCSI v2 firmware via a USB cable or through the SD card.

### USB Method

* Download the latest universal `.uf2` from the [releases page](https://github.com/BlueSCSI/BlueSCSI-v2/releases).
* To have a log file for the firmware update, insert a properly formatted SD card into the BlueSCSI.
* Hold the button on the Pico 1/1w or Pico 2/2w module while connecting the USB cable to your computer.

<img src="https://user-images.githubusercontent.com/79212210/215590851-fab5f598-503d-46d5-96e9-367ead1a2051.jpg" width=50%>

* The Pico will appear as a USB drive labeled "RPI-RP2". You can now release the button.
* Copy the `.uf2` file to Pico's mounted USB drive. After the file has been copied the Pico will automatically eject and restart. If you inserted an SD card before starting the firmware update, you can verify your BlueSCIS has the new version by looking at the `log.txt` file on the SD card.

* If you're still having an issue you can use the [flash_nuke.uf2](https://github.com/dwelch67/raspberrypi-pico/blob/main/flash_nuke.uf2) file to completely wipe the Pico and start over. This is usually unnecessary but easy to try if you are experiencing an odd issue.

> **Note**: There are many power-only USB cables that will **not** work as they do not transmit data. If you have an issue please try a different cable.

### SD Card Method

> [!WARNING] 
> There is currently an issue with updating via SD, please use the USB method for now.

The SD Card method has been problematic for some users, the USB update method is recommended if you run into issues.

* Download the latest `dev.zip` from the [releases page](https://github.com/BlueSCSI/BlueSCSI-v2/releases), unzip it, and place the relevant (Pico or Pico2) `.bin` on the root of a FAT or ExFAT formatted SD Card. 
* Insert the SD card into your BlueSCSI. The next time your BlueSCSI boots up it will flash the latest release and remove the bin file. Do not power off the device while it is updating!

> [!NOTE] 
> If you are having issues updating via the SD Card please use the USB method instead.