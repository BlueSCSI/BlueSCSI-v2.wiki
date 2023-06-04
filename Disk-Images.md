## Macintosh

There are two types of images you'll come across on the internet. **Device** and **Volume**. Only Device images will work with a BlueSCSI.

### Device Image

Device images are byte for byte what is on a real SCSI hard drive. They contain a Partition Map, SCSI Driver, and one or many HFS partitions. 

These images are what you use in a BlueSCSI. 

You can find pre-made blanks & pre-made installed on the [Usage](https://github.com/BlueSCSI/BlueSCSI-v2/wiki/Usage) page - or use [Disk Jockey](https://diskjockey.onegeekarmy.eu/) to create them.

They will work in emulators such as Basilisk II, MAME, and Sheep Shaver. Note: Just because an image boots in a supported emulator does not mean it's a Device image.

### Volume Image

Volume images are ONLY the HFS part of the drive. They do not contain a SCSI driver (so will not work on a real machine) nor partition map.

These are usually found when using Mini vMac and other emulators since they do not emulate SCSI.

### Switching between the two.

1. Drag the image onto [Disk Jockey](https://diskjockey.onegeekarmy.eu/).
2. Convert it!