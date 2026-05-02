This page contains a list of software emulators for various vintage systems that are known to work with images used in BlueSCSI.

* [Macintosh](#macintosh-emulators)
* [Amiga](#amiga)

## Macintosh Emulators

Macintosh emulators are a convenient way to run a vintage Mac OS on your modern system. However, the disk images created by these emulators are often not designed for real Macs and do not emulate SCSI. Therefore, they may not contain the SCSI driver partition that real Macs require and won’t be of any use on a BlueSCSI.

Thankfully, there is an easy solution that lets you use a BlueSCSI compatible disk image with most of these emulators to quickly load software, transfer files, or install an operating system onto that disk image.

Refer to the list of emulators below for specific compatibility information.

### Infinite Mac

[Infinite Mac](https://infinitemac.org/) is an emulator that runs in your browser and backed by Mini vMac, Basilisk, and Sheepshaver (depending on your choice of OS). You can import or export files as well as use BlueSCSI disk images.

* Quick 3min overview: <https://www.youtube.com/watch?v=caHsAaqq024>
* A video tutorial of how to use it by Ron: <https://www.youtube.com/watch?v=2KCb7tuE9Io>

### Snow

Best for System 6 and System 7.

<https://snowemu.com/>

### Mini vMac

Good for System 6 an System 7.

You must use a patched version of Mini vMac that will allow mounting of BlueSCSI images. It can be found here <https://github.com/erichelgeson/minivmac/releases/>

### Basilisk II / Sheep Shaver

Best for System 7.5+ through 9.

These emulators don’t emulate SCSI, but they can use a BlueSCSI image that was created outside of the emulator.

You **MUST** create the image from [Disk Jockey](https://diskjockey.onegeekarmy.eu/) _(choose "BlueSCSI" or "PiSCSI" under the "use with" section)_ or use one of the **pre-made** blanks on the [BlueSCSI Images](BlueSCSI-Images) page for this to work properly.

Those images will include the SCSI driver partition needed for real Macintosh systems, but will also work fine in these emulators.

### PCE / MAME

These emulators DO emulate SCSI! You can use images created from these emulators with the BlueSCSI and vice versa without issue.

### Fixing a disk to work with BlueSCSI

If you just spent hours making a disk image and your BlueSCSI says it's Not a Valid Macintosh disk - fret not. Drag it on top of [Disk Jockey](https://diskjockey.onegeekarmy.eu/) to convert it to a 'drive' image. 

## Amiga

### WinUAE

WinUAE is able to load images and create them - <https://www.winuae.net/>

### HDF (UAE hardfile) vs full disk images

BlueSCSI does not check file extensions, but the contents matter. UAE produces two kinds of `.hdf`:

* **Hardfile** (UAE default): contains only the filesystem, with no RDB or partition table. Will not boot on real Amigas via BlueSCSI.
* **RDB / whole-disk image**: contains the full disk layout including RDB. Works on BlueSCSI.

If your `.hdf` won't boot, check whether it's a hardfile. To convert, mount it under WinUAE and copy the contents into a fresh RDB-formatted image.
