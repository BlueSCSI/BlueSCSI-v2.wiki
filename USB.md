BlueSCSI supports many features over USB.

> [!NOTE]
> Pico 1 and 2 both use USB 1.1

# USB to SCSI Bridge Mode

This mode allows you to connect a SCSI device to your modern computer over USB. You can directly connect a Hard Disk, ZIP drive, or other storage solutions to your modern PC.

This method uses Initiator mode so you'll need a BlueSCSI that supports this mode.

For the 2023.09a and above move the two jumpers to initiator and add this to your `bluescsi.ini` file:

```ini
[SCSI]
InitiatorMSC=true
```

This mode replaces expensive and hard to find vintage SCSI bridges such as Adaptech USBXchange,USB2Xchange, Iomega, XpressSCSI, Castlewood, Microtech, and Ratoc among others.

@nulleric

SCSI
what are some of the names of usb<>scsi bridge devices


# USB Thumb Drive Mode


## SD card

Plug in the BlueSCSI to a computer via USB. By default the SD card will show up as a thumb drive.
To disable this behavior such as when you wish to power the device via a computer add this to your `bluescsi.ini` file:

``ini
[SCSI]
EnableUSBMassStorage=false
```

## Images

If you would like all the currently configured images to be presented instead of the SD card you can set this in the `bluescsi.ini` file:

```ini
[SCSI]
USBMassStoragePresentImages=true
```

# Interactive Console

By connecting to your BlueSCSI via a terminal like CoolTerm, TerraTerm, or Putty and typing `h` you will see a help menu with commands you can run on the BlueSCSI.

```
Available commands:
  r - Reboot
  m - Reboot into mass storage mode
  b - Reboot into uf2 bootloader
  d - Toggle debug logging
  h - Show this help message
```
