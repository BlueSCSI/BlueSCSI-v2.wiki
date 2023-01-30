What to try first:

* Check for any known issues or gotchas on the [Compatibility](https://github.com/BlueSCSI/BlueSCSI-v2/wiki/Compatibility) page.
* Format with [SD Memory Card Formatter](https://www.sdcard.org/downloads/formatter/) Chose the "Overwrite format" option.
* Power the device via USB.
* Use only ONE image on the SD card, Use one from the Mega drive under the [Usage](https://github.com/BlueSCSI/BlueSCSI-v2/wiki/Usage) page.
* Try a different SD card (different brand)
* Update to the [latest version](https://github.com/BlueSCSI/BlueSCSI-v2/releases)
* Review your [board jumpers and config](https://github.com/BlueSCSI/BlueSCSI-v2/wiki/Board-Jumpers-&-Config).

When reporting an issue:

* Include the full `log.txt` and if present `err.txt`
* Enable debug in `bluescsi.ini` on the SD Card:
```ini
[SCSI]
Debug=1
```
