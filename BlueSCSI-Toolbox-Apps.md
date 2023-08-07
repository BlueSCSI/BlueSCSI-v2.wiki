# Introducing the BlueSCSI Toolbox Apps (Beta!)
A set of 68k apps for Macintosh computers, including the <b>SD Transfer Utility</b> and <b>CD Changer</b>, for your BlueSCSI v2.<br>This software is currently in a beta state, be sure to <i>backup your data</i> before using it!
<br>Feel free to contribute in the [GitHub Discussions](https://github.com/BlueSCSI/BlueSCSI-v2/discussions) section.

# About the Transfer Utility
![BlueSCSI-Transfer-Utility](https://github.com/erichelgeson/BlueSCSI-Toolbox/raw/main/images/screenshot.png)

The BlueSCSI Transfer Utility solves an all too common problem - "How do you get files from the Macintosh Garden or anywhere to your vintage Mac?"<br><br>Not everyone has a bridge machine, a network card, the ability to write disks, or the know how to get an emulator setup. They just want their Mac to work! We want to make the process of getting Oregon Trail onto your Mac Plus, or Open Transport to your Quadra as easy as drag and drop.

As the name suggests, the BlueSCSI SD Transfer Utility allows you to place those files you download on your modern computer directly on the SD card in a shared directory. Once you boot up the vintage Mac you can then download files from the SD card to your Mac. We'll even try to fix the file type and creator for you.

You can also upload files from your vintage Mac to your SD card to backup those Claris documents or QuickTake images from the 90's.

# About the CD Changer application
<img src="http://mac84.net/images/bluescsi/CD_Changer_App.png" width=30% height=30%>
<br><br>
The CD Changer application solves the problem of having to restart or shutdown your Macintosh every time you want to mount a different CD from an .iso file. It lets you place dozens of CDs in a special folder in the root of your SD card and use the CD Changer application to choose which disc to mount after the current disc is ejected.
<br><br>
This lets you easily browse through multiple shareware CDs, play games or run applications that require multiple discs, or just keep a few handy disc images on standby.

# Preparing your BlueSCSI and SD card
`Caution! This software is in beta. Backup your data before testing!!`

To use the BlueSCSI Toolbox applications you'll need to first flash your BlueSCSI with the beta firmware. Your SD card also needs to have special folders created in order to work with these Toolbox applications. Once you've done that you can use the applications from the `BlueSCSI Toolbox Beta2.hda` file.

1. Download the beta firmware from [here](https://github.com/erichelgeson/BlueSCSI-Toolbox/releases).
2. Flash the firmware onto your BlueSCSI v2 by following [these instructions](https://github.com/BlueSCSI/BlueSCSI-v2/wiki/Updating-Firmware).
3. Download the `BlueSCSI Toolbox Beta2.hda` file from [here](https://github.com/erichelgeson/BlueSCSI-Toolbox/releases). This contains both the <b>SD Transfer Utility</b> and <b>CD Changer</b> applications, along with some other tools. Copy these to your Mac's startup volume for easy access.
4. Create a new folder titled `shared` in the root directory of your SD card. This will be used for the Transfer Utility.
5. Create a new folder titles `CDImages` in the root directory of your SD card. This will be used for the CD Changer application.

# Using the Transfer Utility
You can use the Transfer Utility to <b>transfer</b> files to and from the `shared` directory of your SD card to your vintage Macintosh. Use your modern computer to put files in the shared directory. You can also <b>upload</b> files from your vintage Macintosh to the shared directory.

1. Ensure you have created the `shared` folder and have placed it in the root directory of your SD card.
2. Boot your vintage Macintosh with your BlueSCSI v2 connected and the `BlueSCSI Toolbox Beta2.hda` set to an unused SCSI ID.
3. Copy the BlueSCSI Toolbox applications to your Mac's startup volume.
4. Launch the SD Transfer application, the contents of the `shared` directory will be displayed.
5. To <b>download</b> a file, select it from the list and choose the <b>Download</b> button.
6. A progress bar will display the status of the download. When the file finishes transferring it can be found in the same folder as the SD Transfer application.
7. You can also <b>upload</b> a file from your vintage Mac to the `shared` directory on your SD card.

> Note:
> * If you upload a file that contains a resource fork to the SD card it will be lost. You can instead use a >compression utility such as StuffIt Deluxe or DropStuff on the vintage Mac to compress the file and retain the >resource fork.
> * If you have multiple BlueSCSI devices connected, choose `File > Next Drive` to switch devices.
> * If you run into a weird state shutdown your Mac, remove the SD card and delete the `bluescsi.ini` file.

# Using the CD Changer
The CD Changer application works by swapping out a mounted CD image with another CD image you choose from the `CDImages` folder on your SD card. Once you eject the CD, the next CD you chose will mount. When you eject the last disc in the set the initial disc will once again be mounted.

1. Ensure you have created the `CDImages` folder and have placed it in the root directory of your SD card.
2. You must have an initial CD set to be mounted with your BlueSCSI in the root directory of your SD card. For example `MacAddict_48.iso` should be in the root directory of your SD card. This disc image should <b>not</b> be in the `CDImages` folder. 
3. Boot your vintage Macintosh with your BlueSCSI v2 connected and the `BlueSCSI Toolbox Beta2.hda` set to an unused SCSI ID.
4. Copy the BlueSCSI Toolbox applications to your Mac's startup volume.
5. Launch the <b>CD Changer</b> application, a list of disc images from the `CDImages` folder will be displayed.
6. Select the disc you want to mount once the current disc has been ejected. Choose <b>Next</b> to set the disc. You can also choose multiple discs by holding down Shift, you can set up to 10 CDs per session.
7. When you eject the initial CD, the next disc you set will be automatically mounted.
8. If you selected multiple discs, they will mount once the next disc has been ejected. When you eject the last disc in the set the initial disc will once again be mounted
> Note:
> * There is a limit of 100 disc image files that can be placed in the `CDImages` folder.
> * The directory and file name of the CD image must be less than 64 characters.
> * If you have multiple BlueSCSI devices connected, choose `File > Next Drive` to switch devices.
> * In rare cases, some initial CD images may cause the CD Changer application to not work properly. Try choosing another initial CD image and try again.
> * If you run into a weird state shutdown your Mac, remove the SD card and delete the `bluescsi.ini` file.

