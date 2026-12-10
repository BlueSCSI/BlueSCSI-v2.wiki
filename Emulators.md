This page lists emulators for vintage systems that work with BlueSCSI disk images.

* [Macintosh](#macintosh-emulators)
* [Amiga](#amiga)

## Macintosh Emulators

A real Mac needs a disk image with a partition map and a SCSI driver. Some emulators make images like that. Others only make a bare volume that a real Mac can't use, but they can still open an image that already has a driver.

| Emulator | Opens BlueSCSI images | Makes BlueSCSI images |
| --- | --- | --- |
| Infinite Mac | ✅ | ✅ |
| Snow | ✅ | ✅ |
| PCE / MAME | ✅ | ✅ |
| DingusPPC | ✅ | ✅ |
| QEMU | ✅ | ✅ |
| Mini vMac | ✅ patched build only | ❌ |
| Basilisk II / SheepShaver | ✅ | ❌ |

If your emulator can't make one, start from a blank image on the [BlueSCSI Images](BlueSCSI-Images) page or from [Disk Jockey](https://diskjockey.onegeekarmy.eu/). Already made one? [Convert it](#converting-an-image-with-disk-jockey).

### Recommended

#### Infinite Mac

[Infinite Mac](https://infinitemac.org/) runs in your browser. It mostly uses Snow and DingusPPC, depending on the OS you pick. It opens BlueSCSI images, and its Export .hda function saves an image that works on a BlueSCSI.

* Quick 3min overview: <https://www.youtube.com/watch?v=caHsAaqq024>
* A video tutorial of how to use it by Ron: <https://www.youtube.com/watch?v=2KCb7tuE9Io>

#### Snow

Snow emulates Macs up to the 68040. It also emulates SCSI, so images made in it work on a BlueSCSI.

<https://snowemu.com/>

#### PCE / MAME

These emulate SCSI. Images move between them and a BlueSCSI in either direction.

#### DingusPPC

Emulates PowerPC Macs. It may be hard to use if you're new to emulators, and may require the command line.

<https://github.com/dingusdev/dingusppc>

#### QEMU

Emulates PowerPC Macs. It may be hard to use if you're new to emulators, and may require the command line.

<https://www.qemu.org/>

### Not recommended

#### Mini vMac

Use [Snow](#snow) instead. Only this patched build opens BlueSCSI images: <https://github.com/erichelgeson/minivmac/releases/>

#### Basilisk II / SheepShaver

Use [Snow](#snow), [DingusPPC](#dingusppc) or [QEMU](#qemu) instead. If you do use them, start from a blank image from [BlueSCSI Images](BlueSCSI-Images) or one made in [Disk Jockey](https://diskjockey.onegeekarmy.eu/) with "BlueSCSI" or "PiSCSI" chosen under "use with".

### Converting an image with Disk Jockey

If you built an image in Basilisk II, SheepShaver or Mini vMac, or your BlueSCSI says it's Not a Valid Macintosh disk, drag it onto [Disk Jockey](https://diskjockey.onegeekarmy.eu/) and choose "BlueSCSI" under "use with". The converted image works on a BlueSCSI and in every emulator above.

## Amiga

### WinUAE

WinUAE is able to load images and create them - <https://www.winuae.net/>

### HDF (UAE hardfile) vs full disk images

BlueSCSI does not check file extensions, but the contents matter. UAE produces two kinds of `.hdf`:

* **Hardfile** (UAE default): contains only the filesystem, with no RDB or partition table. Will not boot on real Amigas via BlueSCSI.
* **RDB / whole-disk image**: contains the full disk layout including RDB. Works on BlueSCSI.

If your `.hdf` won't boot, check whether it's a hardfile. To convert, mount it under WinUAE and copy the contents into a fresh RDB-formatted image.
