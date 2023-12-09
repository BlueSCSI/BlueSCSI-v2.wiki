# BlueSCSI v2 Wi-Fi Setup

BlueSCSI allows you to emulate at DaynaPORT SCSI/Link network device using the Pico-W's Wi-Fi interface. You’ll need the following to get started:

* A BlueSCSI v2 with a Pico W board already installed
* The [latest firmware file](https://github.com/BlueSCSI/BlueSCSI-v2/releases) to enable Wi-Fi functionality
* A Macintosh with System 6 or 7 installed or Atari ST.

## Hardware and Wi-Fi Configuration

1. Download the [latest Wi-Fi enabled firmware file](https://github.com/BlueSCSI/BlueSCSI-v2/releases/tag/v2023.10.12) and follow [these instructions](https://github.com/BlueSCSI/BlueSCSI-v2/wiki/Updating-Firmware) to update the firmware of your BlueSCSI v2.

2. Create a new text file in the root of your SD card and name it `bluescsi.ini`
<br>Ensure the file extension is .ini and not .txt or anything else.

3. Open this text file and enter the text shown below.
<br>Replace _MyWiFi_ with your wireless network name and _pass123_ with your password. Save your file.

_Your text file should look like the example below:_

```ini
[SCSI]
WiFiSSID=MyWiFi
WiFiPassword=pass123
# Optional - Each Pico-W will generate its own MAC address, so normally not needed.
# WiFiMACAddress=00:80:19:C0:FF:EE
```

4. Create another new text file and rename it to `NE4.hda`
<br>The ‘NE4’ stands for network and the SCSI ID (4 is used in this example). Be sure to choose an unused SCSI ID! This will reserve the SCSI ID and allow the Wi-Fi DaynaPORT feature to work. 

## Software Configuration

You’ll need **MacTCP** or **Open Transport** installed on your Mac so you can connect to the internet.

MacTCP will work on System 6 or System 7. Open Transport will work on System 7 or later. Open Transport gives you the option of configuring your IP address via DHCP. If you install Open Transport it will often disable MacTCP.

> Note: Open Transport was included by default in System 7.5.2 and later. You can install Open Transport manually on System 7.1 on Macs with a Motorola 68030 CPU or better and 5 MB of RAM. Version 1.1.2 or 1.3 of Open Transport are strongly recommended for this guide.

## Using MacTCP

1. Load [this .HDA image](https://mega.nz/file/4kpDkQAb#-EEw3HZRrHOgDmK9qKRrM-zrh9OIg55gXgQn6T_JCXM) to your BlueSCSI, it has the following software installers:

 * MacTCP 2.1
 * DaynaPORT Drivers
 * MacTCP Ping
 * Various other Internet utilities and Disk management tools. 

2. Install MacTCP 2.1 by dragging it to the System Folder in System 6. For System 7, drag it into the Control Panels folder. Restart your Mac.

> Note: If you try to install MacTCP in System 7 when you already have Open Transport installed, it will make the MacTCP control panel invisible. Uninstalling Open Transport will make the MacTCP control panel visible.

3. Install the DaynaPORT 7.5.3 drivers via the provided disk image. You must mount he DaynaPORT image file on your desktop as the installer cannot be run from a subdirectory. Once the installer completes - Restart your Mac.

> Note: If using System 6 - you must use the MountImage 11b3 cdev to allow the image to be mounted. The apps included on the HDA image fail in system 6. Once the installer completes - Restart your Mac.

> Note2: If you use the ‘Easy Install’ option the installer it may produce an error saying it cannot overwrite newer versions of Network (and similar) files on your disk. If this happens, instead go back and choose ‘Customize’ and select ‘DaynaPORT SCSI/Link’. This will only install the DaynaPORT driver and not any Apple networking software.

4. Now we’ll configure MacTCP. Open MacTCP and select “Ethernet Built-In”.
<br/>
<img src="http://mac84.net/images/bluescsi/BS_MTCP1.png" width=30% height=30%>
<br/><br/>
You will need to set up a static IP of your wireless network.<br>For example, my router is at 192.168.1.1. I chose a static IP of 192.168.1.73. The subnet mask is usually 255.255.255.0. For DNS (name server) you can use 1.1.1.1 or 8.8.8.8 or your ISP’s DNS server - be sure to set one as the <b>default</b> option. Make sure to note that the instructions do not match the image above - the image is just an example. When closing MacTCP - you will be asked to restart. Upon the reboot - go back into MacTCP and ensure "Ethernet Built-In" is selected. Close MacTCP and proceed to step 5.

<br/><br/>
<img width=50% height=50% alt="BS_MTCP2" src="https://github.com/BlueSCSI/BlueSCSI-v2/assets/271734/4f4ae5e9-c01f-4ca4-af6a-2cf6f2cb454f">
<br/><br/>

5. Now open "MacTCP Ping" and try to ping `1.1.1.1` - if you get a success back, your vintage Mac is now online!
<br/><br/>
<img src="http://mac84.net/images/bluescsi/BS_MTCP3.png" width=30% height=30%>

## Using Open Transport

1. Install Open Transport 1.1.2 or 1.3. Restart your Mac.

> Note: You must have Open Transport version 1.1.1 already installed before installing version 1.1.2. All versions of Open Transport can be found on [MacintoshGarden.org](https://macintoshgarden.org/). For more information about installing Open Transport, see the [PiSCSI guide here](https://github.com/PiSCSI/piscsi/wiki/Dayna-Port-SCSI-Link#open-transport). 

2. Install the DaynaPORT 7.5.3 drivers via the provided disk image. Restart your Mac.

> Note: If you use the 'Easy Install' option the installer may produce an error saying it cannot overwrite newer versions of Network (and similar) files on your disk. If this happens, instead choose 'Customize' and select 'DaynaPORT SCSI/Link'. This will only install the DaynaPORT driver and not any Open Transport or Apple networking software.

3. Open the TCP/IP control panel. From the Connect via drop-down menu choose "Alternate Ethernet". You can then configure your network settings. In most cases, choosing the "Using DHCP Server" option is the easiest. Close the control panel and select Save.

4. Open a web browser to test your connection!

# EtherTalk

When configured to use "EtherTalk Alternative" in the Network Control Panel, AppleTalk traffic will be sent over the BlueSCSI network interface to enable AppleShare and other AppleTalk protocols over Wi-Fi.

Since this traffic is sent as multicast though, some wireless access points will not forward it properly.  Multicast traffic must also be sent at the lowest "[mandatory data rate](https://wirelesslywired.com/2019/05/02/multicast-over-wireless/)" of a Wi-Fi network since it has to be sent to all clients on the network, which means it will be very slow (often slower than wired LocalTalk) and can drop packets.

# Troubleshooting

Review the `log.txt` on the SD card - you should see a network Initialization section if you configured a Network device:

```
=== Network Initialization
WiFi MAC is 00:80:19:C0:FF:EE
Connecting to WiFi SSID "UniFi" with WPA/WPA2 PSK
Successfully connected to WiFi SSID UniFi
```

# Performance

You will not want to use this on a Power Mac where an AAUI or built in ethernet is an option, but for many 68k machines it will allow you to get on to your favorite BBS, FTP site, or browse the web with FrogFind!

A real DaynaPORT connected to a PowerBook 180 using Fetch gets approximately 80kb/sec. The same machine with a BlueSCSI v2 Pico-W gets 60kb/sec.

The Raspberry Pi Pico W is equipped with a 2.4GHz wireless interface and cannot connect to 5GHz wireless networks.