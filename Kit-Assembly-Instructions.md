**(This page is a work in progress!)**

If you ordered a BlueSCSI v2 kit from [an authorized seller](https://bluescsi.com/) you've come to the right page. These easy to follow instructions will help you solder together your BlueSCSI v2 kit and get you up and running.

![BS_Products_Hero_Image](https://github.com/BlueSCSI/BlueSCSI-v2/assets/79212210/690a8264-6f9b-469b-b47d-464d46d0a963)


# Identifying your BlueSCSI v2
The BlueSCSI v2 currently comes in three models, desktop (50-pin), external (DB-25) and laptop (PowerBook) - the visual guide below will help you identify your model.

In addition, each model may have different versions. You can find this version information printed on the PCB itself, sometimes it may be located on the underside of the PCB. The image below shows this information circled. These details may be used to determine support for future functionality.

![BSv2_Version_Info_New](https://github.com/BlueSCSI/BlueSCSI-v2/assets/79212210/94d1327d-7a06-4f66-8621-9b7d5b26af02)

# Required tools
It is recommended that you have some basic soldering experience before proceeding to build your BlueSCSI v2. This [YouTube video playlist](https://www.youtube.com/watch?v=M2Jf8cebwCs&list=PLxfPY-Ebzlk1sb7PFoh4DS7f7tuWc4PuN) is a great place to get started on learning the basics of soldering electronics. 

Generally speaking, you'll need a decent quality soldering iron, a solid pair of tweezers, some good quality flux and leaded solder (if available in your country). In addition, a headband magnifier or magnifying tool is strongly recommended so you can verify the quality of your work. A multimeter with a continuity mode function is also helpful to confirm your solder joins are solid.

# Kit assembly for Desktop (50pin) model
![BS_Desktop_Hero](https://github.com/BlueSCSI/BlueSCSI-v2/assets/79212210/1ee37e80-37ec-4702-b550-ef99404bef3f)

1. Please note, the included Raspberry Pico module is already pre-programmed with the BlueSCSI firmware. You can easily update this firmware as needed using the details on [this page](https://github.com/BlueSCSI/BlueSCSI-v2/wiki/Updating-Firmware).
2. Verify your kit has all the necessary pieces. If you suspect you are missing pieces please reach out to the individual you placed the order from. This model should include the following:

> * BlueSCSI PCB (desktop version)
> * Raspberry Pico board
> * Long pin headers (x2) for the Raspberry Pico
> * 50-pin SCSI port
> * Berg power connector
> * A handful of short pin headers and jumpers
3. **Solder the SCSI header to the PCB:**

On the top of the PCB (the BlueSCSI logo should be facing up) ease the black 50-pin SCSI header into the space marked "SCSI Connector Here". The connector should be positioned as shown in the photo, with the pins facing away from the SD card slot. (This assumes your 50-pin SCSI connector is a 90 degree angle part)
Tip: Flip the board upside-down and ensure the connector is still flush with the board. Then solder the four corner pins to help keep the connector in place while you solder the rest of the pins.
![Desktop_Step_SCSI50_Circled](https://github.com/BlueSCSI/BlueSCSI-v2/assets/79212210/1774051c-122d-4639-97b7-03d2203f96ce)

4. **Solder the Berg power connector to the PCB:**

On the top of the PCB (the BlueSCSI logo should be facing up) ease the white 4-pin berg power connector into the space shown below in the image, the pins should be facing away from the SD card slot.

![Desktop_Step_BergPowerCircled](https://github.com/BlueSCSI/BlueSCSI-v2/assets/79212210/f4581fa7-2e9b-46c8-9eac-518443b05766)
5. **Solder the Raspberry Pico board to the BlueSCSI PCB:**
There are two methods of doing this. For beginners you can use the pin headers to insert pins into the BlueSCSI PCB, solder them to that board, and then place the Raspberry Pico board onto those pins and solder them to that board. For intermediate users, you can place the Raspberry Pico board directly on top of the BlueSCSI PCB and solder them together directly. This often requires more flux and heat, but may be easier for some individuals.

Details for method 1...
Details for method 2...
6. **Solder the required pin headers:**
7. **Optional pin headers:**

Details about soldering the SCSI header to the PCB.
# Kit assembly for External (DB-25) model
![BS_External_Hero](https://github.com/BlueSCSI/BlueSCSI-v2/assets/79212210/6af559c6-0a71-4b26-86a8-5c6add400a4f)

1. Please note, the included Raspberry Pico module is already pre-programmed with the BlueSCSI firmware. You can easily update this firmware as needed using the details on [this page](https://github.com/BlueSCSI/BlueSCSI-v2/wiki/Updating-Firmware).
2. Verify your kit has all the necessary pieces. If you suspect you are missing pieces please reach out to the individual you placed the order from. This model should include the following:
> * BlueSCSI PCB (external version)
> * Raspberry Pico board
> * Long pin headers (x2) for the Raspberry Pico
> * 25-pin SCSI port
# Kit assembly for Laptop (PowerBook) model
![BS_Laptop_Hero_Temp](https://github.com/BlueSCSI/BlueSCSI-v2/assets/79212210/b46d2bdc-8643-4989-a860-1e80ce101198)

1. Please note, the included Raspberry Pico module is already pre-programmed with the BlueSCSI firmware. You can easily update this firmware as needed using the details on [this page](https://github.com/BlueSCSI/BlueSCSI-v2/wiki/Updating-Firmware).
2. Verify your kit has all the necessary pieces. If you suspect you are missing pieces please reach out to the individual you placed the order from. This model should include the following:
> * BlueSCSI PCB (laptop version)
> * Raspberry Pico board
> * Long pin headers (x2) for the Raspberry Pico
> * 40-pin SCSI header
> * 2-pin terminator power header & jumper
# Testing your BlueSCSI v2
# Next steps