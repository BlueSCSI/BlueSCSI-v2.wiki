There have been a large number of SCSI cards made in 8/16-bit ISA, PCI, PCI-X (64-bit PCI), and even PCIe for PCs. While several still have drivers fairly available, they're getting harder to find, along with the knowledge of how to configure/use them or any quirks for them to work properly. As part of the BlueSCSI project, we're collecting links to the drivers for cards tested/vetted with BlueSCSI devices. These same drivers are included in the premade DOS images as well.

[Adaptec ISA/EISA/VLB/PCI SCSI Card Drivers](https://1drv.ms/u/c/e8373c602844ee6e/EbPbM14I2hFGhTbpUjIcGaoBgSXLngeFY_bleitPWOOrmA?e=IL72yK)
* The included README.TXT file has a breakdown of which SYS driver to use for each model of Adaptec SCSI card all the way up to their Ultra2 Wide cards. CDROM and Removable/Non-INT13 disk drives are included as well.

[HP Vectra XU 5/xx](https://1drv.ms/u/c/e8373c602844ee6e/EUloVYSYxRVGvw2pO2hbwtgBVozJ04uMTdH1w2Utw2i7qg?e=czGOhX)
* This is a very specific driver for the AMD SCSI controller in the HP Vectra XU series. It _will not_ work for other AM53C875 or AM53C974 cards, causing a system hard lock when it loads.