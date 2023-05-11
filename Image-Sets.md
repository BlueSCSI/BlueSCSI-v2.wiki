### Hard Disk Image Sets

* Any hard disk images should be placed in root dir / of SD card or Dir2 ... Dir9 defined in [SCSI] Global config
* Rename every hard disk image as CD#0-XXXX.IMG or CD#0-XXXX.HDA to Specified SCSI ID # ( # should be 0 - 7 )

### CD-ROM Image Sets

## Fixed way (not recommended)
* Single or multiple CD-ROM images could be placed in any dir defined by Global config
* Rename every CD-ROM image as HD#0-XXXX.IMG or HD#0-XXXX.HDA to specified SCSI ID # ( # should be 0 - 7 )

## Loop mode (recommended)
Multiple CD-ROM images can be cycled automatically when CD-ROM drive is ejected (dragged to trash), it should be defined in bluescsi.ini as below:
* Define a SCSI ID # for CD-ROM drive in [SCSI#]  ( # should be 0 - 7, 3 is default for Macintosh CD-ROM drive)
* Place all CD-ROM images into a <imagedir> such as /CDImages , the <imagedir> should not defined in [SCSI] Global config
* Use TYPE = 2 to define all images as CD-ROM , no need to rename every image anymore
* Define IMG0 ... IMG9 for every CD-ROM image one by one as IMG# = <imagedir><imagename>

**The sample of bluescsi.ini :**

`[SCSI]`  
`ReinsertCDOnInquiry = 1`  
  
`[SCSI3]`  
`Product = "CD-ROM Drive"`  
`Type = 2`  
`IMG0 = /CDImages/OS761S_CH691-1634A.iso`  
`IMG1 = /CDImages/OS753S_CH006-0125.iso`  
`IMG2 = /CDImages/SuperWingCommander.toast`  
`IMG3 = /CDImages/Ultimate Doom.toast`  
`IMG4 = /CDImages/StuffIt Deluxe 5.5 CD.toast`  
`IMG5 = /CDImages/MacBench 5.0 CD.toast`  
`IMG6 = /CDImages/MacBench 4.0 CD.toast`  

