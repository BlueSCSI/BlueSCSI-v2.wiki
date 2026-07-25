BlueSCSI front panel is an option hardware add-on that includes a Web interface for managing your BlueSCSI along with buttons and a screen for managing the BlueSCSI. 

> [!NOTE]
> This front-panel and web interface is in beta. Please flash the [Panel build](https://github.com/BlueSCSI/BlueSCSI-v2/releases/tag/panel) of the firmware.
> Feedback is welcome!



## Features

* Upload files to the SD card over Wi-Fi
* Download files from the SD card
* Update firmware (BlueSCSI firmware and front panel)
* Edit the .ini file
* Eject/Inject CD's
* and more!

### Supported BlueSCSI's

The front panel works on all BlueSCSI models - very early BlueSCSI models or models without a QWIIC connector will need one soldered on. Models from 2023.10a+ have this connector.

> [!NOTE]
> Pico **1** based BlueSCSI's can only support only one of the following features at a time: Front Panel or DaynaPORT or S/PDIF Audio. Pico2 or Ultra BlueSCSI's do not have these limitations.

## Updating

Currently you will need to flash either the `*-v2.bin` or `*-ultra.bin` file depending on which BlueSCSI you want to use it with. The front panel has both I2C and SPI ports for both v2 and Ultra models.

## Enabling use with BlueSCSI v2

Please note that usage with BlueSCSI v2 requires the addition of an option line in your `bluescsi.ini` file to enable communications with the front panel. Under the [SCSI] section, add the line `EnableFrontPanel=true`

```ini
[SCSI]
; Only for v2, ultra is on by default:
EnableFrontPanel=true
```
## Wi-Fi

The front panel includes Wi-Fi capability for remote management through a web browser.

### Initial Wi-Fi Setup

On first boot (or after a Wi-Fi reset), the front panel creates its own Wi-Fi access point:

* SSID: BlueSCSI-FrontPanel<br/>
* Password: frontpanel123<br/>
* IP Address: <http://192.168.4.1><br/>
* Hostname (Zeroconf/mDNS): <http://bluescsi.local>

Once you have connected using the above details you can then enter your own Wi-Fi details so the front panel connects to your personal Wi-Fi on every boot. If you need to reset your Wi-Fi status (back to the default AP mode) for any reason you can use the front buttons to navigate the settings menu. Then choose the Wi-Fi sub menu and then choose Reset Wi-Fi.

## Button Layout

| Button   | Position | Functions
| -------- | ------- | ------- |
| Up  | Top | Navigate up, previous image |
| Down | Bottom  | Navigate down, next image |
| Select (✓ symbol)  | Right | Confirm selection, enter menu |
| Cancel (× symbol)  | Left | Cancel, exit menu, eject |

