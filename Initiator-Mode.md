## Initiator Mode

*This is the guide to cloning physical SCSI drives - hard drives, CD-ROMs, Zip/Jaz, MO, and other SCSI devices - to image files using BlueSCSI.*

### What Is Initiator Mode?

"Initiator" is the SCSI term for a "Host Device", or "The device which initiates communication on the SCSI bus".  For reference, "Target" is the SCSI term for a device like a Hard Drive, CD-ROM, Tape Drive, etc.  A Target is the device which the Initiator is attempting to communicate with. 

The Initiator can be a Mac, PC, Amiga, SCSI add-in card, etc.  It can even be SCSI hard drives on occasion in later versions of SCSI.

> [!NOTE]
> Initiator mode is available on the following hardware versions:
> * Ultra and Ultra Wide of any hardware version
> * 50 Pin Desktop **`2023.09a` or later**
>
> Please check your board version before continuing. 

### Why is it useful?

This allows you to directly connect your compatible Desktop version (See Note above) BlueSCSI to a vintage SCSI drive and copy data from it without needing a bootable "Host Device".  So you can directly take a "Drive Image" so to speak, straight onto BlueSCSI.  Significant changes were necessary to enable Initiator Mode, and it does not work with older hardware versions.  It is not expected for Initiator Mode support to be added to other hardware styles due to the higher complexity and manufacturing cost.

### Testing

Initiator Mode has been tested to copy data between BlueSCSI devices, and a few hard drives have been tested as well.  Support for Tape Drives and other Targets is currently unknown, and would require test devices.

### Instructions

> [!IMPORTANT]
> Update to the latest firmware before starting. See [[Updating Firmware]].

* Initiator Mode **requires** BlueSCSI Ultra, BlueSCSI Ultra Wide, or a Desktop BlueSCSI version 2023.09a, 2023.10a, or later.

> [!TIP]
> Start with a known-good, short (under 1 meter) SCSI cable. Old or marginal cables are the single most common cause of imaging failures in Initiator Mode, and they typically show up as `scsiHostWrite: sent N bytes, expected M` lines in `log.txt`. If you see that signature, swap the cable before suspecting the drive or firmware.

> [!NOTE]
> It is recommended you monitor the [USB Serial](https://github.com/BlueSCSI/BlueSCSI-v2/wiki/Developers-(Advanced)#usb-serial) output on your computer to see progress and inspect errors while the image process is running.
>
> The Pico-W LED will not work during SCSI communication. Use the ACT LED/LED headers to monitor if no Serial USB is available.


## Follow These Steps for BlueSCSI Ultra and Ultra Wide:
1.  Update to the latest firmware. See [[Updating Firmware]].
2.  Install the SD card you would like to use for making backup images
3.  Set the DIP switch labeled "Initiator Mode" to "ON" (this means the switch is closer to the words "Initiator Mode" on the PCB)
4.  Ensure the PWR_ON jumper is installed
5.  Connect your BlueSCSI to the Target device of your choosing (probably a hard drive), using any necessary SCSI connector adapters
6.  **NOTE:** Remember termination considerations, both ends of the bus need to be terminated
  * Some Target devices can terminate the bus, but require Termination Power to do so
  * BlueSCSI Ultra and Ultra Wide can send power to the Termination Power line with the `Back Feed` jumper set
7.  Power your Target with whatever setup is necessary (Old ATX power supplies are handy for this)
8.  Apply Power to BlueSCSI
  * Power can be via USB-C or the Molex / Berg(floppy type) connectors on the BlueSCSI
    * If using USB-C, the power adapter needs to be able to supply at least 2 amps
  * BlueSCSI will now scan the bus for Targets
  * During Target scan, LED D6 will blink regularly
  * It can take some time to scan for Targets, especially older hard drives which take awhile to respond
  * You can connect a USB-C cable and open a [Terminal](https://github.com/BlueSCSI/BlueSCSI-v2/wiki/Developers-(Advanced)#usb-serial) to see realtime output.
9. When a Target device is discovered by BlueSCSI, the drive image process starts
  * LED D6 will blink more rapidly during data copy
  * Data transfer speed will vary substantially per Target device
10.  After data copy is complete, LED D6 will blink slowly again and continue scanning the bus until power is removed
11. Assuming there is only one Target device on the bus (multiple are supported), after the fast blinking stops and slow blinking is seen again power can be removed at any time
  * If you have several Targets, it's best to wait for at least 30 seconds of slow blinking before removing power from everything to ensure that BlueSCSI has started and completed the copy process across all Targets

## Follow These Steps for BlueSCSI Desktop 50-pin:
1. Update to the latest firmware. See [[Updating Firmware]].
2. On your SD card, create a file named `bluescsi.ini` with the following contents:

```ini
[SCSI]
InitiatorMode=1
EnableUSBMassStorage=0
```

3. Install the SD card into BlueSCSI
4. Move the jumper labeled `Initiator` and `Target` to the `Initiator` side
![Initiator](https://github.com/user-attachments/assets/c41bd5d8-8d2f-407c-b47f-48d4726b0bda)
5. Install a jumper on the standalone `Initiator` jumper near a screw hole toward the middle of the board (by C21, C15)
![Initiator_Mode](https://github.com/user-attachments/assets/388ed4aa-2caa-4667-86a9-1c0da92def77)
6. Connect your BlueSCSI to the Target device of your choosing (probably a hard drive), using any necessary SCSI connector adapters
7. **NOTE:** Remember termination considerations, both ends of the bus need to be terminated
  * Some Target devices can terminate the bus, but require Termination Power to do so
  * BlueSCSI can send power to the Termination Power line with the `Back Feed` jumper set, when powered via the floppy power connector or USB-C (2023.09a only).  2023.10a can be powered via MicroUSB on the Pico.
  * BlueSCSI has a built-in terminator that can terminate one side of the bus, set `TRM_ON` by the SCSI connector
![Termination_On](https://github.com/user-attachments/assets/b1c2e72d-d072-4593-a350-b744f6aa45f6)
8. Power your Target with whatever setup is necessary (Old ATX power supplies are handy for this, as they usually also include a floppy power connector)
![Full_Setup](https://github.com/user-attachments/assets/dc58f905-d7d6-4525-b80f-e747e0703403)
9. Apply Power to BlueSCSI
  * Power can be via USB power, SCSI Bus (if target device supplies TERM Power), or the Berg(floppy type) connector on the BlueSCSI
  * BlueSCSI will now scan the bus for Targets
  * During Target scan, the ACT LED will blink regularly
  * It can take some time to scan for Targets, especially older hard drives which take awhile to respond
  * You can connect a USB cable and open a [Terminal](https://github.com/BlueSCSI/BlueSCSI-v2/wiki/Developers-(Advanced)#usb-serial) to see realtime output.
10. When a Target device is discovered by BlueSCSI, the drive image process starts
  * The ACT LED will blink more rapidly during data copy
  * Testing has achieved up to 3 megabytes per second of transfer speed during data copy, but this will vary substantially per Target device
11. After data copy is complete, the ACT LED will blink slowly again and continue scanning the bus until power is removed
12. Assuming there is only one Target device on the bus (multiple are supported), after the fast blinking stops and slow blinking is seen again power can be removed at any time
  * If you have several Targets, it's best to wait for at least 30 seconds of slow blinking before removing power from everything to ensure that BlueSCSI has started and completed the copy process across all Targets

### After The Copy

On your SD card, there will be a new file named `HDX0_imaged.hda`, where `X` is the SCSI ID of your Target device.  And the `log.txt` file will contain information about the drive's capacity, sectors read, and an approximate read speed.

To use BlueSCSI as a Target again, the two jumpers must be moved back.  Remove the standalone Initiator jumper and switch the other jumper back to the Target side.

### Removable Devices

Removable devices such as CD's or Zip disks will eject after imaging. New media can be inserted and will be imaged.

### Migrating from SCSI2SD

If you have an existing SCSI2SD setup and want to migrate to BlueSCSI, Initiator Mode is the easiest way to copy your disk images across:

1. Connect the SCSI2SD to BlueSCSI's SCSI bus (mind termination as described above)
2. Put BlueSCSI in Initiator Mode following the steps for your hardware version
3. BlueSCSI will scan the bus and copy each detected SCSI image to its SD card
4. The resulting `HDX0_imaged.hda` files are in native BlueSCSI format and can be used directly in Target Mode

This is generally easier than extracting and converting images with desktop tools, especially on Windows where raw disk access utilities are limited.

### Adapters

Many times you may need to adapt the 50 pin SCSI cable to something that matches your target device:

* [40 to 50 pin SCSI adapter](40-Pin-to-50-Pin-SCSI-Adapter-wiring)

### What to do if imaging fails or stalls

Before debugging deeper, treat cabling as the prime suspect. Old SCSI ribbon and IDC cables degrade with age and corrosion, and a marginal cable that worked years ago in a different machine is often the root cause of "weird" imaging errors today.

* Replace the cable with a known-good, short (under 1 meter) SCSI cable.
* Re-seat both connectors and verify the keying / pin 1 orientation.
* Verify termination on both ends of the bus.
* Re-check the `log.txt` file. The signature `scsiHostWrite: sent N bytes, expected M` almost always indicates a cable problem (the target dropped out of the DATA_OUT phase mid-transfer), not a firmware or drive bug.
* Only after a fresh cable still fails should you suspect the target drive itself.

### What to do if sectors fail

As of the 2026.02.08 firmware release, there is a new INI file option to assist with sector transfer failures.  BlueSCSI initiator mode normally just goes from sector 0 to the end of the drive when making a disk image.  But there may be cases where you want or need to start at a specific sector when imaging a hard drive.  This INI option allows you to start at a specified sector number.

In the INI file, use the option "InitiatorStartSector" to tell BlueSCSI which sector to start at on the specific SCSI ID of the target drive (this is in decimal notation, not hex).
```ini
[SCSI4]
InitiatorStartSector=57760
```
In this example, the target device is SCSI ID 4 and BlueSCSI will start at sector 57760 when imaging.
Note that this option does *not* overwrite any existing image files.  It will make a new image file like usual and data will start at that point in the file.  You will need to manually splice the data together into an output file.

### Compatibility

Expect broad compatibility with SCSI Hard Disks. If you find one that doesn't work please open an [issue](https://github.com/BlueSCSI/BlueSCSI-v2/issues) with a debug log.

#### Working

The following drives have been imaged with Initiator Mode successfully.  Reports of successful drive imaging are appreciated.

* Bernoulli 150 External
* Conner CFA540S
* Conner CP2105S
* Conner CP30175E
* Conner CP3040A
* Digital RZ23 / Conner CP3100D
* Fujitsu M2513A6 640MB 3.5-inch Magneto Optical Drive (tested with 128MB and 230MB MO Disks)
* Fujitsu MCJ3230SS 2.3GB 3.5-inch Magneto Optical Drive (tested with 128MB and 230MB MO Disks)
* Fujitsu M2681SAM aka M2681S-512
* IBM WDS-280 80MB OEM (Apple/PowerBook Duo 210)
* IBM 4GB OEM (Apple)
* IBM DPSS-309170 (SCSI-3)
* IBM Type DCHS
* Insite I325VM Floptical (tested with 1.44MB floppy)
* Iomega Jaz 1GB Removable Media Drive Model# V1000S 
* Iomega Jaz 2GB Model number V2000S (tested with 1GB Jaz disk)
* Iomega Zip 100 (Power the drive on after the BlueSCSI is powered)
* Iomega Zip 250 Model Number Z250S (We found we had to remove BlueSCSI termination and terminate the Zip drive for it to work)
* Maxtor 73455SR
* MiniScribe 20
* NEC CD-3010A CD-ROM Drive
* Plextor CD-RW Model PX-W4012TS
* Quantum CTS80S
* Quantum Fireball
* Quantum LPS52S
* Quantum ProDrive
* Quantum ProDrive CTS160S
* Quantum XP34300
* SCSI2SD
* Seagate ST-1096N
* Seagate ST-12550N
* Seagate ST-1280N
* Seagate ST-138N
* Seagate ST-1480N
* Seagate ST-150176LC
* Seagate ST-157N
* Seagate ST-19101W (with adapter; original drive was corrupted, but vintage OS recognized some data on the image)
* Seagate ST-296N
* Seagate ST-32151N
* Seagate ST-3283N
* Seagate ST-39173W (with adapter; original drive was corrupted, but vintage OS recognized some data on the image)
* Seagate ST-5108N
* SyQuest EZ135S 135MB removable platter harddrive
* SyQuest Dynatek RMD-270 270MB removable media drive
* Toshiba MK2326FB 340MB 2.5" SCSI (40 pin, 2mm) harddrive