Hard Disk image files are placed in the root directory of a `exFAT` (preferred, allows larger drive images) or `FAT32` formatted SD card. Use a premade or blank disk below. You can have up to 7 image files on one BlueSCSI.

> [!NOTE]
> BlueSCSI images are also compatible with the [PiSCSI](https://piscsi.com) and other [[Emulators]].

> [!WARNING]
> If no image files are present on the SD card, BlueSCSI will operate in **[[RAW Mode]]**, presenting the entire SD card as a single hard drive. Your vintage system may then format the card in its native filesystem (e.g. Amiga FFS, Apple HFS), making it unreadable by modern computers. While raw mode is a valid configuration, most users will want to use image files instead. In raw mode, `bluescsi.ini` is not available and you cannot manage multiple disk images. To avoid raw mode, make sure at least one image file (e.g. `.hda`) is on the SD card before first boot. If you've entered raw mode unintentionally and have no important data on the card, reformat it with the [SD Card Formatter](https://www.sdcard.org/downloads/formatter/) utility and start fresh with an image file.

### Premade BlueSCSI Images

You can find a list of premade, blanks, and more under the [BlueSCSI Images](BlueSCSI-Images) page.

### Image Files

The naming convention is as follows (file name max 64 characters). Note you may use multiple images at a time with different SCSI ID's.

`HDxy_512.hda`, `CDxy_2048.iso`

Image Type (required):

* `HD` - Hard Disk
* `CD` - Optical
* `FD` - Floppy
* `MO` - Magneto Optical
* `RE` - Removable
* `TP` - Sequential Tape
* `ZP` - Zip100 Drive

`x` - Image SCSI ID - optional, if not provided defaults to `1`. `0-7`. Supports up to 7 devices at a time.

`y` - LUN(Logical Unit Number) - (Optional, defaults to `0`, currently only supports `0`)

`512` - Sector size. Optional - only set if you need to change. Defaults to `512` if unsure. `256`, `512`, `1024`, `2048`, `4096`, & `8192` supported.

### Image Directories

Multiple images can be cycled automatically when a removable drive is ejected (CDROM, Floppy, Tape, Zip, etc)

Create a folder on the SD card named `CDX` where `X` is the SCSI ID you wish to use and `CD` is the type (eg: `CD3`, `ZP2`) . Then copy in any number of images files into the folder. The images are cycled in alphabetical order.

Other examples:

* Tapes on ID 1: `TP1`
* Floppy Disks on ID 2: `FD2`
* etc...

> [!NOTE]
> If your CD is not re-inserted you may need to enable [ReinsertCDOnInquiry](https://github.com/BlueSCSI/BlueSCSI-v2/wiki/bluescsi.ini#ReinsertCDOnInquiry).<br>You can also use the CD Changer application from the [BlueSCSI Toolbox](https://github.com/BlueSCSI/BlueSCSI-v2/wiki/Toolbox) to switch CD images.

### Examples

`HD10_512.hda` - Hard Disk at SCSI ID 1, LUN 0, sector size of 512.

`HD6 - System 7 Quada 700.hda` - HD at SCSI ID 6, LUN 0, and 512 sector size.

`HD50_512 System 6.0.8L LC.hda` - Hard Disk at SCSI ID 5, LUN 0, sector size of 512. Text between block size and .hda is ignored.

`CD3 Myst.iso` - CD at SCSI ID 3.

### Video Tutorials

If you'd like a video walk through of these steps here are a few:

* [Getting your BlueSCSI working on your classic Mac is WAY easier than you think (Rons Computer Videos)](https://www.youtube.com/watch?v=szXAcwyee9g)
* [Tutorial - SD Card Prep BlueSCSI (GeekyBit)](https://youtu.be/WuXM1oGt8cE)
* [Tutorial - Blank Image BlueSCSI (GeekyBit)](https://youtu.be/2O-2HR9pJlI)
* [Giving a Mac Plus a hard drive with Disk Jockey and BlueSCSI (One Geek Army)](https://youtu.be/iYZ_fzYy1yY)

#### Bad 

`HD99_712 foo bar fizz buzz buzz buzz foo bar fizz buzz bang.hda` Over 64 chars and invalid SCSI/LUN/Block size

If no image files are found, the green LED on the Pico module will pulse on and off. Check the `log.txt` on the root of the SD card for any errors.


### CD Images

Any raw format of CD images may be used such as `.iso`, `.bin/.cue`, and some `.toast` images.

Examples:

* `CD3-Myst.iso`
* `CD1-DOOM.toast`
* `CD6-Civ II.bin/CD6-Civ II.cue (bin/cue must be named the same.`

> [!NOTE]
> Some `.toast` images are not actually CD images but HFS partitions. Use Disk Jockey to convert them to a `.hda` image.