# BlueSCSI V2 Hardware

This page exists to answer questions about what features exist in each version of BlueSCSI V2 hardware, and to call out hardware design decisions.

## 2023.09a Desktop
Features Added:
* Initiator Mode
* I2C connectivity
* Dual SD Slots, one Micro and one Full Size (Use only one at a time)
* USB-C power port onboard

Features Removed:
* Option Switch Jumpers (these have been basically unused)

Design Decisions:
* The termination switch chip was discontinued, changed to using LVTH245 plus a discrete mosfet switch.  LVTH handles 8 lines of termination and the mosfet handles the last one (SCSI uses two banks of 9 signals, and most chips these days only do 8 or 16 bits at a time).

## 2022.12a Desktop
Features:
* External LED jumpers
* Onboard power and activity LEDs
* Option Switch Jumpers
* Switchable Termination
* Power Isolation Jumper (allows for USB power to the Pico without any draw from the host system)
* Term Power Back-Feed
* Single SD slot, Full Size
* SCSI Bus Reset Button

Design Decisions:
* Using Raspberry Pi Pico instead of embedding the RP2040

## 2023.06a DB25
Features Added:
* About 30% shorter

Features Removed:
* Switchable Termination (termination is now always on)
* SCSI Bus Reset Button (using too much space)

Design Decisions:
* Many people commented that the prior DB25 was too long.  This version removes some features, but decreases the length substantially.


## 2022.11a DB25
Features:
* Switchable Termination
* Option Switch Jumpers
* Single Micro SD slot
* SCSI Bus Reset Button

Design Decisions:
* Kept switchable termination on this model to increase possible use cases
* Using Raspberry Pi Pico instead of embedding the RP2040

## 2023.10a PowerBook / 2.5 Inch SCSI
Features Added:
* I2C connectivity

Features Removed:
* Option Switch Jumpers (these have been basically unused)
* SCSI Bus Reset Button (impossible to get to inside a PowerBook)

Design Decisions:
* Updated to allow SMD-soldering the Pico directly onboard
* Termination switch chip was discontinued, same design decision as Desktop in that regard

## 2022.11a PowerBook / 2.5 Inch SCSI
Features:
* Onboard Power and Activity LEDs
* Solder pads for external LED
* Switchable Termination
* Option Switch Jumpers
* Single Micro SD slot
* SCSI Bus Reset Button

Design Decisions:
* Using Raspberry Pi Pico instead of embedding the RP2040

## 2023.03a Centronics 50 Pin
Features:
* Onboard Power and Activity LEDs
* Switchable Termination
* Option Switch Jumpers
* Single Micro SD slot
* SCSI Bus Reset Button

Design Decisions:
* Using Raspberry Pi Pico instead of embedding the RP2040