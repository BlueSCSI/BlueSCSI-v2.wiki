Using a BlueSCSI image in an emulator is a convenient way to load software or install an operating system. Since most emulators were made before disk emulators like BlueSCSI, they do not emulate SCSI! This can cause confusion, so take a look at the emulator of your choice below for any gotchas!

# Macintosh Emulators

## Basilisk II / Sheep Shaver

While these emulators don't emulate SCSI - they can be used with a BlueSCSI image if the image is created outside the emulator. 

**NOTE**: You **MUST** create the image from [Disk Jockey](https://diskjockey.onegeekarmy.eu/) or use one of the pre-made blanks on the [[BlueSCSI Images]] page for this to work properly as they include the SCSI driver partition.

In Disk Jockey, you must specify that you wish to create an image for BlueSCSI or RaSCSI and NOT for Basilisk or SheepShaver (otherwise they will not have the required SCSI driver).

## PCE / MAME

These emulators DO emulate SCSI! You can use images without issue.

## vMac Mini

There is no way to currently use a BlueSCSI image with vMac.