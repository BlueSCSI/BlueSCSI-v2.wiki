We expect compatibility to be **universal**.
As you test, please add any machines missing here.

## Macintosh

See the speed of your Macintosh's bus [here](https://mac84.net/web/vintage-macintosh-scsi-data-transfer-rates/)

### Working

> [!NOTE]
> Assume all work! This is not an exhaustive list.

* Plus[*](#plus), Portable[*](#portable), SE, SE/30, LC, LC II, LC III, LC 475, Classic, Classic II, Color Classic, IIci, IIsi[*](#iisi), IIcx, IIfx, Quadra 605, Quadra 610, Quadra 650, Quadra 660av, Quadra 700, Quadra 800, Quadra 950, Performa 575, Performa 600, Performa 630

* Power Macintosh 4400, 6100, 6300/160, 6500/300, 7300, 7600, 8100, 8500, 8600, 9600, G3, TAM, ANS[*](#apple-network-server-ans)

* PowerBook 140/170, 180, 520/540

* PowerBook Duo 2300, when configured for SCSI mode (Duo 2300 is IDE-native)

* PowerBook Wallstreet, via external SCSI port

#### NuBus SCSI Cards

* PLI QuickSCSI-F
* MicroNet NuPort III (Hard Disk images only, CD images will cause a crash on boot)
* FWB SCSI JackHammer, including Wide with the BlueSCSI Ultra Wide. Requires JackHammer driver 3.2.6.

### Working with caveats

#### Plus
* Requires some special configuration. Go to <https://ini.bluescsi.com> and click `Mac Plus` to download a special `.ini` configuration file, place it in the root of your SD card.
* The Plus does not have an internal 50 pin SCSI bus. DB25 only. There is a mod called the [Clipper Plus](https://jcm-1.com/product/clipper-plus/) which can add an internal 50 pin connector.
* The Mac Plus does not provide term power. You will have to provide power via USB or do the [diode mod](https://tinkerdifferent.com/resources/mac-plus-scsi-term-power-mod.123/).
* SCSI upgrade cards for the Macintosh 128K and 512K, like the Dove MacSnap or the Levco MonsterMac, use Macintosh Plus ROMs and will work with the appropriate Mac Plus `.ini` configuration file
* Debug is currently not supported when using `System=MacPlus`

#### Portable
* Requires configuration file. Go to <https://ini.bluescsi.com> and click `Mac Plus` to download an `.ini` configuration file, place it in the root of your SD card.
* Requires a 34 pin adapter.

#### IIsi

The IIsi does not provide `TERM POWER`. It must be powered via the Berg connector or USB.

From the IIsi service manual:

> "The 85C80 [SCSI controller] does not provide the internal SCSI disk drive with termination power; the drive provides the termination power.”

#### Clones

* Power Computing PowerCenter Pro - Adaptec UltraSCSI PCI

#### Mac's with a replacement ROM SIMM

If you are using a 3rd party ROM SIMM in your SE, SE/30 or other Mac with a ROM SIMM slot you may need to modify your System file to enable the machine to boot. If your machine stops at the initial logo review this page for instructions on how to apply the fix: https://www.bigmessowires.com/mac-se30-with-upgraded-rom 

#### Apple Network Server (ANS)

Install CD must be on the internal bus on ID0 and disconnect the original CD drive.
The internal bus does not provide `TERM POWER`, though the external DB25 bus does.

### 10 MB/sec Bus Macs

These macs have a Fast SCSI 10MB/sec bus and can take full advantage of BlueSCSI v2's speed:

> Among the Power Macintosh series, the 7300, 7500, 7600, 8500, 8600, 9500, and 9600, Beige G3 all have 5 MBps narrow SCSI-2 on their external bus and a second internal bus (with no external connector) that runs Fast SCSI at 10 MBps

* [Mac SCSI Overview](http://chrislawson.net/writing/macdaniel/2k1120cl.shtml)
* [Vintage Macintosh SCSI Data Transfer Rates](https://mac84.net/web/vintage-macintosh-scsi-data-transfer-rates/)

## Lisa

### Working

* Lisa [GALSCSI](https://github.com/alexthecat123/Lisa-GALSCSI-Card)

## Apple II

### Working

#### Apple IIGS:
* Apple Rev C SCSI Card
* RAMFast Rev C & Rev D SCSI Card
* Apple Hi-Speed SCSI Card
* CMS II SCSI Card
* GG Labs SCSI Card
* [DosFox's FoxSCSI](https://github.com/DosFox1/FoxSCSI---An-Apple-ii-SCSI-Card-) - clone of Apple Rev C SCSI Card, with termination power

## Pippin Prototype

### Working - HD and CD and BlueSCSI Toolbox changing CD!
* [Mac84 - A PROTOTYPE Apple Pippin Game Console!?](https://www.youtube.com/live/LJ7HrORFYMk?si=jAzzJCQjK9bmRmdF)

## BeBox

### Working

* BeBox Dual PPC 603e 133Mhz - Rev. 6 motherboard
```ini
[SCSI]
System="Generic"
```

## Silicon Graphics (SGI)

### Working

* O2 - IRIX 6.5.30
* Fuel - IRIX 6.5.30
* Indigo 2 - IRIX 6.5.30
* Indigo - IRIX 5.3
```
[SCSI]
EnableSCSI2=1
PhaseChangeDelay = 15
```

or
```
[SCSI]
Quirks=0
EnableSCSI2=0
SpeedGrade="TurboMax"
MaxSyncSpeed=20
```

## IBM RS/6000

* 43p-140 - AIX 4.3.3, 5.1L
* 43p-150 - AIX 4.3.3, 5.1L, 5.3
* 44p-170 - AIX 4.3.3, 5.1L, 5.3


## HP / Agilent

### Working

* HP / Agilent 16702B

* HP Apollo 9000/735 PA-RISC Workstation

* HP 715 Series

* HP 9000 Series 362/382 Controller - tested dumping and using HDD images from original drive and usage of 3rd party images. Both HP Basic and HP-UX booting and working fine.

Example of bluescsi.ini file for 362/382:
```ini
[SCSI]
System="Generic"
[SCSI6]
Vendor="HP"
Product="Blue"
SectorsPerTrack=123
HeadsPerCylinder=4
```
Name of the file with image - ```HD60_C2203.hpi``` .

## Dell

### Working

* PowerEdge 1800
  * Via Motherboard SCSI Connector
  * Tested with TurboMax config for high speed

## DEC / Compaq

### Working

* DEC VAX 4000 (_Pele_), tested in console, OpenVMS 7.3, seems to work without VMS quirks mode
* DEC AlphaServer 300 (_Melmac_), tested SRM console, OpenVMS 6.2-1H3, Windows NT 3.51 SP5
* DEC Alpha PWS a-series, later revision (_MiataGL_) with onboard QLogic 1040 controller (tested in SRM)
* DEC AlphaServer 800, tested Windows NT 4, OpenVMS 8.4
* DEC Alphastation 500 400mhz, SRM Console 6.9 & 7.2, installed Tru64 UNIX 5.0
* Compaq Alphaserver DS10, tested OpenVMS 8.4, Tru64 UNIX, Windows NT4, Windows 2000 RC
* DEC 3000 600S, Tru64 UNIX 5.0 - installed via ISO and tested in multiuser mode. Internal as well as externally connected.
* DEC MicroVAX 3100-85, OpenBSD/vax 5.8 - installed via ISO and tested in multiuser. Don't expect blazing performance.
* DEC PDP-11/23 with UC07 QBUS SCSI card and BSD 2.9

Use 512K sectors. Example for DEC-like CD-ROM emulation, which may be necessary on VAXen:

```ini
[SCSI6]
Type=2 # CD
Vendor="DIGITAL"
Product="RRD42 (C) DEC 4.5d"
BlockSize=512
```

## Sun

### Working

* Sun SPARCstation 5 (_Aurora_), tested in firmware and Solaris 2.6
* Sun SPARCstation IPX, tested in firmware (PROM v2.4), SunOS 4.1.4, and Solaris 2.6
* Sun SPARCstation 20, tested in firmware and Solaris 8
* RDI PowerLite 50 (SPARC Laptop, 50MHZ SuperSPARC CPU, Solaris 2.6, Powerbook BlueSCSI version emulating two drives that were previously imaged via initiator mode)
* SPARCengine Ultra AXi (BlueSCSI Ultra Wide), tested with Solaris 7. Requires firmware v2026.04.19-dev or later for hard disk and CD-ROM enumeration.

#### Hard drives

SunOS/Solaris are picky about drive geometry - file system creation may fail using default settings.  Use the ```HeadsPerCylinder``` and ```SectorsPerTrack``` settings to change them to a value more in line with what is expected.  When in doubt, it's been reported that ```HeadsPerCylinder = 16``` and ```SectorsPerTrack = 128``` work as good general values.

You can also use the values in the Sun installation media's ```format.dat``` to set up drives matching pre-defined configurations.  This is especially helpful for SunOS 4.x which does not have any autodetection of drive parameters.  The following example is the line for the "SUN2.1G" preset:

```
disk_type = "SUN2.1G" \
: ctlr = SCSI : fmt_time = 4 \
: ncyl = 2733 : acyl = 2 : pcyl = 3500 : nhead = 19 : nsect = 80 \
: rpm = 5400 : bpt = 44823
```

Using the data from that entry, create a disk image of size ```(ncyl + acyl) * (nhead * nsect * 512)``` bytes.  Then, in ```bluescsi.ini```, set ```HeadsPerCylinder``` to the value of ```nhead``` and ```SectorsPerTrack``` to the value of ```nsect```.

Example ```bluescsi.ini``` entry for a drive matching the above SUN2.1G specification:

```ini
[SCSI3]
Vendor = "SEAGATE"
Product = "ST32550N"
Version = "1.0"
Serial = "T3751351"
HeadsPerCylinder = 19
SectorsPerTrack = 80
```

The following table has the values for all the standard Sun disk configurations provided in SunOS 4.1.4:

| Drive definition | ncyl | acyl | nhead | nsect | # of 512-byte sectors | Disk image size (bytes) | 
| --- | --- | --- | --- | --- | --- | --- | 
| SUN0104 | 974 | 2 | 6 | 35 | 204,960 | 104,939,520 |
| SUN0121 | 1520 | 2 | 4 | 39 | 237,432 | 121,565,184 |
| SUN0207 | 1254 | 2 | 9 | 36 | 406,944 | 208,355,328 |
| SUN0327 | 1545 | 2 | 9 | 46 | 640,458 | 327,914,496 |
| SUN0424 | 1151 | 2 | 9 | 80 | 830,160 | 425,041,920 |
| SUN0535 | 1866 | 2 | 7 | 80 | 1,046,080 | 535,592,960 |
| SUN0669 | 1614 | 2 | 15 | 54 | 1,308,960 | 670,187,520 |
| SUN1.0G | 1703 | 2 | 15 | 80 | 2,046,000 | 1,047,552,000 |
| SUN1.05 | 2036 | 2 | 14 | 72 | 2,054,304 | 1,051,803,648 |
| SUN1.3G | 1965 | 2 | 17 | 80 | 2,675,120 | 1,369,661,440 |
| SUN2.1G | 2733 | 2 | 19 | 80 | 4,157,200 | 2,128,486,400 |

#### CD-ROMs

512 byte sectors need to be used, otherwise you may encounter ```data transfer overrun``` errors. Both the OpenBoot prompt (device `cdrom`) and Solaris expect the drive at SCSI ID 6 per default. Example config for Sun-like CD-ROM emulation, not necessary but fun:

```ini
[SCSI6]
Type=2 # CD
Vendor="TOSHIBA"
Product="XM-4101TASUNSLCD"
BlockSize=512
```

## Atari

### Working

* Atari TT via SCSI  
> [!NOTE]
> Special care has to be taken with termination. If you have internal and external devices, testing shows that the internal device's termination has to be OFF for the chain to work, since the DB25 has an always-on termination and the TT considers both on the same chain.

* Atari MegaSTE via internal SCSI/ASCI adapter  
> [!NOTE]
> With the MegaSTEs internal host adapter you cannot use the the DaynaPort emulation together with a bootable hard drive. The DaynaPort drivers for STiNG and MiNT require LUN 0, just like the bootable hard drive. This means that you cannot have both. Whether the authors of these drivers (both still active developers for the Atari) are going to improve this is not clear. Both are aware of this problem. Other software like ExtenDOS 4 might also be affected.
There is a <a href="https://www.hddriver.net/en/news.html#hddriver_12_patch">potential makeshift</a>, though.

* Atari Falcon 030 via HD50 SCSI port
> [!NOTE]
> The Falcon 030 has an HD50 SCSI port on the back. Use an HD50 to Desktop 50-pin adapter and HD50 cable to connect to a standard BlueSCSI v2 Desktop board.

## Amiga

> [!NOTE]
> If you have an `33c93` series SCSI chip and having issues please see [this note](#a-note-on-the-amwd-33c93-ab-scsi-chips)

> [!NOTE]
> **PFS3 / DirectSCSI users:** Use **[pfs3aio](https://github.com/tonioni/pfs3aio) v3.1 or newer** (available on Aminet as `disk/misc/pfs3aio.lha`). Older PFS3 / PFS3DS and `pfs3aio` < v3.0 have a DirectSCSI write bug ([fixed in `pfs3aio` commit `a1558b0`](https://github.com/tonioni/pfs3aio/commit/a1558b0c0410e47077fc6b8e3568b62fc7ef604d)) where writes larger than `MaxTransfer` send the total transfer size as `scsi_Length` while clamping the `WRITE(10)` CDB to `MaxTransfer` — causing DMA SCSI controllers (such as Phase5 CyberStorm/Blizzard/Fastlane) to hang in STATUS until BlueSCSI's watchdog resets the bus (*"Unexpected Phasechange"* / *"Disk update failed"*).

### Working

* Amiga Blizzard 1230 IV with SCSI kit - 
Tested with Blizzard 1230 firmware 8.2 and 8.5. Older firmware versions might have issues. You can update the firmware of the Blizzard 1230. Tested DB25 Mini and both V2 desktop and Ultra 50 pin versions (those desktop versions need an adapter to convert 25 pin to 50 pin). All work without any ini file adjustments.

* Amiga 3000 - Motherboard SCSI
1. Set `EnableSCSI2=0` in `bluescsi.ini`
2. If BlueSCSI is not your lowest ID drive, boot from another disk to HDToolBox and save config. After that the Amiga will find it on boot.
3. Download [SCSI-Prefs](https://aminet.net/package/driver/media/SCSIPrefs) and enable Synchronous Transfer. You need a clock battery to save settings. 

* Amiga 3000 - ReSDMAC (internal SCSI)
Tested with BlueSCSI v2 (Pico W). WiFi works. Negotiates synchronous mode at 5 MB/s.

* Amiga A3000/A4000 CyberStorm Mk2 with SCSI module
1. Use RDBFlags on Aminet to set synchronous mode for a speed boost. Do not use the P5 tools as they do not understand large disks.
Example: RDBFlags Device cybscsi.device UNIT 1 SYNC
2. Set your Mask in HDToolBox to `0xFFFFFFFE`. This is not the default setting.

* Amiga 4000 TF4060 with A4091 or Fastlane Z3
1. The mask value in the partition configuration has to be changed to `0x0FFFFFFF`. This is to limit DMA to the first 128 MB of RAM. DMA over this address range results in a crash.

* Commodore CDTV (Original or Matze clone SCSI card) - Same as 1&2 for Amiga 3000.

* Amiga [A2091](https://blog.worldofjani.com/?p=7485)

* Amiga [Supradrive 500XP](https://blog.worldofjani.com/?p=8148)

* Amiga 500 GVP HD8

* Amiga 500 A590 Rom V.7 Kickstart 1.3 & 3.2
```ini
[SCSI]
System="Generic"
EnableSCSI2=0 ; Off
PrefetchBytes=0
[SCSI0]
SectorsPerTrack=32
HeadsPerCylinder=1
```

* Amiga 500 Boil 3 Kickstart 1.3 & 3.2

```ini
[SCSI]
System="Generic"
EnableSCSI2=0 ; Off
PrefetchBytes=0
[SCSI0]
SectorsPerTrack=32
HeadsPerCylinder=1
```

* [MacroSystem Evolution 2000](https://amiga.resource.cx/exp/evolution2000) card for the Amiga 2000  
Works out of the box! :))

* DataFlyer Plus (Revision 2.3) SCSI

* Amiga 2000 with TRUMPCARD SCSI Interface
Use a 100MB Amiga disk image. You must use a fresh copy of the TRUMPCARD setup utilities floppy, as it auto-installs only the first time. Boot Workbench from floppy, then select the Conner 100MB drive in the TRUMPCARD drive type menu. Follow the TRUMPCARD instructions from there and it will boot independently.

```ini
[SCSI]
EnableSCSI2=0
```

## Commodore 8-bit

### Working
* [CMD HD](https://www.c64-wiki.com/wiki/CMD-HD) SCSI controller/drive for the C64/C128 works fine with a suitably-named disk image.  A dump of a previously-configured HDD is a good place to start since it'll have the controller's DOS and partition table ready-to-go.

  Termination must be enabled on the BlueSCSI.  The CMD controller can address multiple "drives", but the first/main disk image must appear as SCSI ID 0, LUN 0, and thus be named `HD00 xxxxx.hda` (xxxxx being optional of course, but something descriptive such as "CMD-HD" is a good idea).

  It is unknown whether the CMD controller can provide termination power, so it is recommended that you construct a cable to get power from the controller's header to the BlueSCSI via its Berg connector.  This header has the standard 5v/GND/GND/12v pinout, with 5v being on the pin next to resistor R2, and a Berg connector with its middle latch bump shaved off fits it, so this cable can be easily made from salvaged wiring (say from a defunct ATX power supply).

## NeXT

### Working

* NeXTstation
* 25MHz 68040 NeXTStation Color
* Intel NeXTStep 3.3 with AHA-2940

```ini
[SCSI]
System="NeXT"
```

## Acorn 

### Working 

* Acorn AKA31/AKA32
* Castle 16bit
* Castle 16/32bit SCSI II
* Cumana 16bit
* Cumana 16/32bit SCSI II
* Lingenuity 8bit
* Morley 16bit uncached
* Morley 16bit cached
* Oak Solutions 16bit
* Power-Tec/AlSystems SCSI/1/2/3 16/32bit
* A680 motherboard

Ensure `SCSIFSBuffers` is configured to 0 for Morley cards, or they throw all sorts of errors (not BlueSCSI specific).

For CDROM access, the standard Acorn CDFSSoftSCSI driver (as per AKA35) doesn't work - you must softload the CDFSSoftSCSI2 / CDFSSoftPower module.

## Torch

### Working 

* Torch Triple X (Caretaker1.3 - assumed 1.2 should also work)

Set 'Quirks' to 'OMTI'. Boot image must be HD00.hda otherwise Caretaker complains and halts as it expects to boot from SCSI 0, LUN 0.

## Samplers

### Working

#### Akai
* MPC2000XL (tested with BlueSCSI v2 Pico 2W)
* S1000
* S2000
* S3000XL

Akai samplers and MPC units often (always?) use SCSI ID 6 to identify themselves, so avoid using images that use ID 6, or assign another ID to the device.

#### E-mu
* E5000
* E6400 (see note below)
* Emax
* Emulator E4K
* ESI-32
* ESI-2000
* ESI-4000

The ESI samplers must have firmware 3.02 installed (it's on a pair of EPROMs). Previous versions of the firmware cause incompatibilities and no amount of fiddling in the bluescsi.ini will do. 3.02 works flawlessly.

⚠️🔥⚠️ E6400, mostly with BlueSCSI Ultra: The Molex connector in the E6400 has its 5V and 12V pins swapped! Do NOT power a BlueSCSI Desktop using the Molex connector coming from the sampler without somehow swapping the 2 wires first!

#### Ensoniq
* ASR-10
* EPS-16+

#### Korg
* Triton

#### Kurzweil

* K2000
* K2500

> [!NOTE]
> The internal 50-pin SCSI cable may need to be plugged in backwards(!) See this [Discussion](https://github.com/erichelgeson/BlueSCSI-v1/discussions/155#discussioncomment-10799847) for details.

#### Peavey
* SP

#### Roland
* S-550
* S-750
* S-760 (external power supply for the pico might be necessary if the bluescsi DB25 version is connected externally to the S-760)
* XV-5080

#### Yamaha
* A4000
* A5000
* EX5R (tested externally with DB25 version, desktop version internally not working so far / unconfirmed)

## Professional Audio Gear

### Working

#### Roland
* VS-880 Digital Studio Workstation (BlueSCSI v2 DB25 powered directly from the SCSI bus)

#### Yamaha
* AW4416 - Hard disk multitrack recorder

Pay attention to what is explained in the AW4416 manual, supplement (v1.2 1.3) and supplement (v2) documents in regards to formatting. 'Original' is used for backing up and restoring songs while 'FAT16' is used for exporting and importing wav files. Disk Jockey v2 may not be the best solution to create images because of multiple partitions and size limitations. Check Custom Disk Images (Advanced) under BlueSCSI Images in the wiki on how to create hda image files for the BlueSCSI v2 connected to the internal SCSI port of the AW4416. The difference between the AW4416 and the AW4416A is that the latter has an ATAPI IDE CD recorder/player, not a SCSI one. In that case an IDE to SD is a the way to go. Avoid images using ID-6 since it is reserved for the AW4416 itself. If you use the external SCSI connector at the back of the AW4416, be aware an occupant CD recorder/player has ID-3 by default (jumper defined). 

#### 360 Systems
* InstantReplay Model DR-550 - Hard Disk Audio

Used Initiator mode to dump a very loud Quantum Fireball ST and then target mode in place of the hard drive. 

## Chyron VME Systems

### Working

* Chyron Imagestor, Maxine, Max! — 68k VME-based broadcast graphics systems
  * Connection: DB25 BlueSCSI via CN50-to-male-DB25 cable with female DB25 gender changer
  * Factory DD images boot identically to physical drives

## Motorola VME Systems

### Working

* MVME147 - UNIX System V (mid 1990s)

## IBM PowerSeries (PowerPC workstations)

### Working
* ThinkPad PowerSeries 820 laptop

Uses unusual 512 byte block size for CD-ROM access, will work using
```ini
[SCSI]
Quirks=0
System=Generic

[SCSI2]
BlockSize=512
```

## IBM PS/2

### Working

* IBM PS/2 Model 57SX, Model 77 486SLC2, Model 95XP 486 using below settings
* IBM PS/2 Model 56SX type 8556 and Model 56SCL2 type 9556. Internal SCSI on the motherboard, supplies term/bus power. Set the system type in `bluescsi.ini`:

```ini
[SCSI]
System="Generic"
;PhaseChangeDelay=275 ; optional, if you get an IML error
```
<br>

> [!NOTE]
> The boot drive must be set up from scratch - Reference disk, FDISK, Format, and always set to ID 6. <del> The _System Partition_ on the boot drive appears to have some kind of check that makes the drive setup hardware specific.</del> the BIOS is stored by the _Reference Diskette_ during the initial setup in special HDD partition called IML - _Initial Microcode Load_ - and as that name suggests the BIOS is loaded from there, i.e. from the HDD and not from ROM on the mainboard. IML partition location and size depend on the exact HDD drive parameters, which prevents using image from one drive with another drive having different parameters (for more details: https://ardent-tool.com/IBM_SCSI/SCSI_over_1GB.html). Hence, you don't seem to be able to use an image (with System Partition) from a real harddrive and put it on the BlueSCSI and expect to boot from it. Also, **never ever** open a bootable image on a modern computer (use .hda in the image file name instead of .img which a modern OS might scan or preview)

For accessing emulated CD-ROM drive images use and install "SCSI CD-ROM Driver Disk" (SCSICDRM.EXE) available at https://www.ardent-tool.com/storage/CDROM.html#Instal_IBMCDROM.

IBM PS/2 Model 80 with a Tribble SCSI adapter card, OS/2 3.x — tested with the CD changer workflow (cycling through multiple CD images via the eject command).

> [!NOTE]
> When using the CD changer feature on OS/2 3.x, set `ReinsertAfterEject` on the CD-ROM's per-device section in `bluescsi.ini`.

#### Additional setup notes

* The Reference Disk may show the drive size as `???MB` — this appears to be a limitation of the Reference Disk utility with non-IBM drives and does not prevent operation.
* Keep disk images at or below the largest drive IBM sold for your specific model (e.g., 400MB for the Model 56SX) to avoid potential issues with the Reference Disk utility.
* IML error `99912` / `19990022` indicates the System Partition is missing or invalid. Use the Reference Disk's _Backup/Restore System Partition_ option to install it — note that restoring the System Partition may not fully resolve the IML error in all cases.
* The drive will still boot via _Start Operating System_ even if IML errors appear during POST.
* ELKS `fdisk` reports the correct drive geometry, which can be useful for verifying the image is presented properly to the host.

## Intel Professional Workstation LP486E

### Working

[Intel LP486E](https://theretroweb.com/motherboards/s/intel-professional-workstation-lp486sx-20e-) has SCSI controller on motherboard and secondary (?) built-in BIOS supports booting from single internal SCSI drive out of the box.

## PC 

### Expansion Cards Working

* Adaptec AHA-29160 32-bit PCI card (term/bus power, tested in DOS, Win98SE)
* Adaptec AHA-2930CU 32-bit PCI card (term/bus power, tested in DOS, Win98SE, Win XP)
* Adaptec AHA-2940 & AHA-2940UW 32-bit PCI card (term/bus power, tested in DOS, Win95)
* AMD PCscsi II (AM53C974 controller) 32-bit PCI card (term/bus power, tested in DOS)
* Promise SCSIPLUS (SYMBIOS 53C815 controller) 32-bit PCI card (term/bus power, tested in DOS)
* Adaptec AHA-1542C 16-bit ISA card (term/bus power, tested in DOS, Win95, Win98SE)
* Adaptec AHA-1742a 32-bit EISA card (term/bus power, tested in DOS, Win95)
* Adaptec AHA-2742a 32-bit EISA card (term/bus power, tested in DOS, Win95)
* Future Domain TMC-850 8-bit ISA card (term/bus power, tested in DOS)
* Data Technology DTC-3280AS 16-bit ISA card (term/bus power, tested in DOS)
* BusLogic BT-542B 16-bit ISA card (term/bus power, tested in DOS)
* SIIG SCSI Pro 16-bit ISA card (term/bus power, tested in DOS)

* Iomega Zoom Zip SCSI Accelerator 16-bit ISA card (tested in DOS/Windows 3.11) <sup>1</sup>

<sup>1</sup> Install Zip Tools software in DOS and Windows to install all SCSI drivers, then use a utility such as Trantor SCSIWorks to add HDD and CD ROM capability. Ensure drive images are filled with 0s. Fdisk refused to format, used TFormat utility on SCSIWorks to format disk.

* Adaptec ASC-29160 64-bit PCI card (term/bus power, tested in DOS) <sup>2</sup>
* Adaptec ASC-39160 64-bit PCI card (term/bus power, tested in DOS) <sup>2</sup>

<sup>2</sup> v4.0a SP3 drivers from https://theretroweb.com/uploads/drivers/fms-on-cd-v40a-sp3a-662a42ea349d9509404853.zip CD-ROM support with SHSUCDX.COM https://github.com/adoxa/shsucd (NOTE: Setting up CD-ROM in DOS with MSCDEX.EXE has compatibility issues).

### Seagate ST02

This 8-bit ISA adapter may not work out of the box and needs a newer BIOS (3.2 or 3.3) that can be obtained from [minuszerodegrees.net](https://www.minuszerodegrees.net/rom/rom.htm) and burned to an EPROM/EEPROM. Use the following `bluescsi.ini` settings to be able to boot from a disk image:

```ini
[SCSI]
EnableSCSI2=0 ; Off

[SCSI0]
HeadsPerCylinder=4 ; Any small value should work such as 4, 6, 8  
```

## PC Laptops Working

* Samsung S5200

## FM Towns

### Working

* FM Towns II FRESH E
* FM Towns UX - external via the rear Centronics 50 port, using an IDC-to-Centronics cable to a BlueSCSI v2 Desktop

## X68000

### Working

#### SCSI interface
For X68000 with SCSI interface

* Turn termination off on the board
* Use the following `bluescsi.ini` file settings

```ini
[SCSI]
System="X68000-SCSI"
```

#### SASI interface
For X68000 with SASI interface (original/ACE/PRO (centronics 50 pin connector marked as "HARD DISK"))

* Turn termination off on the board
* Install the SxSI bootloader (include in master disk V3)
* Use external power
* Use the following `bluescsi.ini` file settings

```ini
[SCSI]
System="X68000-SASI"
```

> [!NOTE] 
> You may need to mount the drive on ID 3.

To get the X68000's HD BUSY LED to be controlled by the BlueSCSI, connect the centre (+) terminal of the BlueSCSI LED header to pin 34 of the SASI cable.  This is typically (but not always) a red wire, at the centre end of the run of 9 wires.  See [here](https://gamesx.com/wiki/lib/exe/detail.php?id=x68000%3Adon_t_have_a_sasi_scsi_cable&media=x68000:x68000_20pin_to_50pin_sasi_cable_diagram.jpg) for pinout.

## A note on the AM/WD 33C93 A/B SCSI Chips

Note the AM33C93A, AM33C93B, WD33C93A, WD33C93B which are common on Amiga and other systems in that era.

A longer phase change delay is needed (longer than the SCSI spec) for these chips. You can set this via the .ini file:

```ini
[SCSI]
PhaseChangeDelay = 15 ; if still having issues bump it by 5-10 till stable
```

15 seems to be the magic number. there should be no performance decrease as this is only for the phase change.

Users were using `EnableSCSI2=false` but that should be avoided and was just masking this issue.

## Arcade 

### Working

* CPS3
* Konami GV - Requires CD images to be placed within a folder called CD4 as the system BIOS will not boot from any other SCSI ID.

## PC-9801

### Working
There were several 1st party and 3rd parties' SCSI interfaces for PC-9801 series, and the following setting was confirmed with IF-92B. But these specific requirements seem to be very common for the series as these values come from the fact SCSI BIOS requires geometry information obtained via non-standard SCSI commands, and most interfaces assume these values for 3rd party devices. Official boards may need `Vendor=NEC` in addition to the setting below. Note that each interface would have another size limit, e.g. IF-92B v1.10 firmware recognize only <1GB disk, and can use 512MB of it.

```ini
[SCSI]
System="Generic"
SectorsPerTrack=8
HeadsPerCylinder=32
```

## Harris Computer Systems

### Working

* NightHawk 4800 - CX/UX 6.2 (BlueSCSI Ultra 50 pin)
