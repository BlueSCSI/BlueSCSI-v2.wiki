# BlueSCSI v2 WiFi Setup

BlueSCSI allows you to emulate at DaynaPORT SCSI network device using the Pico-W's WiFi interface. This feature is currently in beta.

You will need a BlueSCSI with a Pico-W and to flash the beta WiFi firmware found here https://github.com/BlueSCSI/BlueSCSI-v2/pull/59

## Configure wireless network

Create a `bluescsi.ini` file in the root of the SD card

Put your WiFi Info:

```ini
[SCSI]
WiFiSSID=MyWiFi
WiFiPassword=foobar123
# Optional: If you have more than one BlueSCSI WiFi connected to 
# the same network you will have to change your MAC address:
# WiFiMACAddress=01:23:45:67:89 # Default is 00:80:19:C0:FF:EE
```

## Create Network Adapter

To create the Network SCSI device create a file named `NE4.hda` - where the NE stands for Network and the number is the SCSI ID. Be sure to pick an unused SCSI ID.

# MacTCP Setup

Use [this HFS drive image](https://mega.nz/file/4kpDkQAb#-EEw3HZRrHOgDmK9qKRrM-zrh9OIg55gXgQn6T_JCXM) which has the following:

* MacTCP 2.1 / OpenTransport 1.3
* Daynaport Drivers
* MacTCP Ping
* Various other Internet utilities

Install MacTCP 2.1 by dragging it to the System Folder in MacOS 6. For System 7 drag it into the control panels folder.

Reboot

Install the DaynaPORT drivers.

Reboot

## Configure MacTCP

You will need to set up a static IP of your wireless network. For example my router is at `192.168.1.1`. I chose a static IP of `192.168.3.73`. The subnet mask is usually `255.255.255.0`. For DNS (name server) you can use `1.1.1.1` or `8.8.8.8` or your ISP’s DNS server - be sure to check one as default.

Now open MacTCP and try to ping `1.1.1.1` - if you get a success back, your 1980’s Mac is now online!

# OpenTransport

Instructions coming soon - works the same as PiSCSI's - https://github.com/PiSCSI/piscsi/wiki/Dayna-Port-SCSI-Link#open-transport 

# Troubleshooting

Review the `log.txt` on the SD card - you should see a network Initialization section if you configured a Network device:

```
=== Network Initialization
WiFi MAC is 00:80:19:C0:FF:EE
Connecting to WiFi SSID "UniFi" with WPA/WPA2 PSK
Successfully connected to WiFi SSID UniFi
```

# Performance

You will not want to use this on a PowerMac where an AAUI or built in ethernet is an option, but for many 68k machines it will allow you to get on to your favorite BBS or FTP site or browse the web with frogfind!

A real DaynaPORT connected to a PowerBook 180 using Fetch gets approximately 80kb/sec. The same machine with a BlueSCSI v2 Pico-W gets 60kb/sec.