![BlueSCSIv2 Hero Home](https://github.com/BlueSCSI/BlueSCSI-v2/assets/79212210/9b759a7f-8fe6-4bb3-a456-40771a5c3875)

BlueSCSI is an open source, open hardware, and open design SCSI solution for vintage computers. It's designed to replace a SCSI hard drive inside of your vintage computer or device, but it can also do so much more! 

It is built by a community of makers, and you! Checkout the BlueSCSI v2 announcement [here.](https://bluescsi.com/v2)

## Just received a BlueSCSI?
> * If you received a BlueSCSI kit, please refer to these [kit assembly instructions](https://github.com/BlueSCSI/BlueSCSI-v2/wiki/Kit-Assembly-Instructions).

This section will help get you started with using your BlueSCSI. This wiki has plenty of helpful pages located on the sidebar of this page, in addition you can use the search function to help find a topic.

### How does it work?
The BlueSCSI uses a Raspberry Pi Pico board and an SD card to emulate the functionality of a hard drive, CD drive, removable storage drive, or even a floppy drive! This is accomplished by using **disk image files** on your SD card. These image files are presented to your vintage computer or device as a real SCSI drive, so your system is unaware it's actually using a modern BlueSCSI. You can even use multiple disk images and disk types (hard drive, CD, etc.) at the same time.

You can use premade image files created by members of the community or create your own, check out the [BlueSCSI Images](https://github.com/BlueSCSI/BlueSCSI-v2/wiki/BlueSCSI-Images) page for details. Disk image files must be named using a **special naming convention** so the BlueSCSI understands what type of device the image file is emulating (hard drive, optical disc, removable disk, etc). These file names also designate the SCSI ID, LUN and sector size of the disk image. Please see the [Usage](https://github.com/BlueSCSI/BlueSCSI-v2/wiki/Usage) page for helpful examples of how to name your disk images.

The BlueSCSI can be **powered** by the SCSI termination power provided by your computer's SCSI controller. In some cases you may only need to plug in the SCSI connection for your BlueSCSI to work. However, if your system doesn't have termination power, you can instead power the BlueSCSI via a Berg power cable _(Desktop model only)_ or via a USB cable connected to the Raspberry Pico Board. The `log.txt` file on the BlueSCSI's SD card will record the voltage detected on the Pico board to help you troubleshoot any low power problems.

## Looking for Support?

* Try the new and improved [[Troubleshooting]] guide first!
* [Open Retro SCSI Discord](https://discord.gg/GKcvtgU7P9)
* [TinkerDifferent](https://tinkerdifferent.com)
* [GitHub Discussions](https://github.com/BlueSCSI/BlueSCSI-v2/discussions)

## Looking to buy a Kit or Assembled? 

* [https://bluescsi.com](https://bluescsi.com)

## Looking to build your own?

* [[Build it Yourself]]


If you are looking for the documentation for the v1.x hardware, [click here](https://github.com/erichelgeson/BlueSCSI/wiki).