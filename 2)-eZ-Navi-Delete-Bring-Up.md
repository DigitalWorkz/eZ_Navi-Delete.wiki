This page is for information on how to bring up a new system from programming the bootloader to updating the Bluetooth firmware.

**PLEASE READ THIS!** It explains how to program the eZ Navi-Delete board with the project firmware and applies to both DIY assembled boards and purchased boards.

The eZ Navi-Delete is intended to be programmed over USB after installation so that it can receive power (using a laptop). If you would like to power the board to program it externally, there are several ways to do so and are covered in the last section of this page. It is highly recommended to go through the next sections and ensure that you setup the Arduino IDE and test that it all works properly. No hardware is needed until you are ready to actually program the board.


# Loading the Bootloader
The eZ Navi-Delete project leverages the STM32duino bootloader which allows program code to be uploaded via the USB interface instead of over UART1. This makes uploading and updating the project code very simple as long as the proper driver is installed. Below are the steps to setup the drivers for windows to see the USB interface as a Maple Mini COM port for programs like the Arduino IDE to program to. Programming this bootloader is done over the ST-Link interface with ST programmer since UART1 is used for the Bluetooth interface and may be populated. 

* ... UPDATE ME ...


# Arduino IDE Build Environment
For simplicity, this project used the Arduino build environment to compile and flash the STM32 32-bit MCU that the eZ Navi-Delete hardware uses. There are only a few things that need to be done in order to set this up, including installing the proper compilation tools and drivers. The [Arduino IDE can be downloaded](https://www.arduino.cc/en/software) from the official site.

## Installing the STM32 CORE
There are two STM32 COREs that work with the Arduino environment. This procedure will cover how to install the core that the project is currently using (from Roger Clark), since it is compatible with the Maple Bootloader that allows programming the STM32 over the USB port.

Installing support for non-Arduino devices is quite simple. Simply:
1. Launch the Arduino IDE and click File->preferences.
2. Click the icon next to "Additional Boards manager URLs:" and copy the following into the text box:

    `http://dan.drown.org/stm32duino/package_STM32duino_index.json`

<p align="center">
  <img src="https://github.com/radensb/eZ_Navi-Delete/blob/master/img/support/bringup/adding_STM32_core_url.png" width="720" alt="accessibility text">
</p>

3. Click on Tools->Board:->Boards Manager and scroll down to find "STM32F1xx/GD32F1xx boards and click the Install box.
<p align="center">
  <img src="https://github.com/radensb/eZ_Navi-Delete/blob/master/img/support/bringup/install_STM32_core.png" width="1080" alt="accessibility text">
</p>
4. Once installed, confirm that the STM32 Boards (Arduino_STM32) option is available. The eZ Navi-Delete uses the STM32F103C series device.
<p align="center">
  <img src="https://github.com/radensb/eZ_Navi-Delete/blob/master/img/support/bringup/confirm_STM32_avail.png" width="1080" alt="accessibility text">
</p>
5. Select the following settings in the Tools menu and build a test program to confirm that the environment can compile it.
<p align="center">
  <img src="https://github.com/radensb/eZ_Navi-Delete/blob/master/img/support/bringup/set_settings_test.png" width="1080" alt="accessibility text">
</p>

## Installing the Maple Drivers
The Maple drivers allow the PC to access the DFU mode of the STM32 over USB so that the Arduino IDE can program it just like any other Arduino based device over the USB port. To install the drivers, we just need to download the Github Repo that has them and run some BAT files.
1. Download the following GitHub repo as a ZIP:
   * https://github.com/rogerclarkmelbourne/Arduino_STM32
     
<p align="center">
  <img src="https://github.com/radensb/eZ_Navi-Delete/blob/master/img/support/bringup/dl_drivers.png" width="720" alt="accessibility text">
</p>

2. Extract the ZIP and navigate to "\Arduino_STM32-master\drivers\win" and run:
    * install_drivers.bat (this may take a few minutes)
    * install_STM32_COM_drivers.bat

<p align="center">
  <img src="https://github.com/radensb/eZ_Navi-Delete/blob/master/img/support/bringup/installing_drivers.png" width="1080" alt="accessibility text">
</p>


# Building the eZ Navi-Delete Codebase
Now that the Arduino IDE can compile for STM32F103 device and program code over the USB port, it time to get setup to compile the project.

## Installing the Prerequisite eZ Navi-Delete Libraries
The libraries needed will eventually depend on what version of the code is desired. Install the libraries that are needed based on the desired functionality. Start by downloading the needed repos as ZIP files (same as done for the drivers).

* Base Model Z AC Dial Control Module: (current implementation)
  * [MCP2515 CAN Controller](https://github.com/autowp/arduino-mcp2515)
  * [Everytime](https://www.arduinolibraries.info/libraries/everytime)

* App Control via Bluetooth:
  * Future work.

Once the ZIP files are download, install them in the Arduino IDE:
1. Select Sketch->Add .ZIP Library
2. Select the ZIP file that was downloaded and click Open
<p align="center">
  <img src="https://github.com/radensb/eZ_Navi-Delete/blob/master/img/support/bringup/install_lib.png" width="1080" alt="accessibility text">
</p>
3. Repeat for other library ZIP files

## Compiling the project
Now that the Arduino IDE is setup with the needed libraries installed, the eZ Navi-Delete repo can be downloaded and build. To do this
1. Download the eZ Navi-Delete repo as a ZIP (just like the libraries) and extract it
    * A location like Documents\Arduino is prefered
2. Navigate to src\eZ_Navi-Delete and double click on eZ_Navi-Delete.ino
    * This will load the Arduino IDE with the eZ Navi-Delete project
<p align="center">
  <img src="https://github.com/radensb/eZ_Navi-Delete/blob/master/img/support/bringup/launch_ino.png" width="1080" alt="accessibility text">
</p>

3. Click the Verify Check button and confirm that it builds. Ensure the same settings used in the test build are selected
    * A successful build will look like the test build with the summary of resources used
<p align="center">
  <img src="https://github.com/radensb/eZ_Navi-Delete/blob/master/img/support/bringup/ez_build_complete.png" width="1080" alt="accessibility text">
</p>


# Flashing the eZ Navi-Delete Board
After a successful build, the programming can be flashed to the eZ Navi-Delete board over the USB port thanks to the Maple Bootloader.

1. Power up the ez Navi-Delete board by applying 12V to the appropriate universal connector pins
2. Plug a USB cable with a mini style connector into the eZ Navi-Delete USB port and connect it to the PC
    * Windows will make a "USB connected" chime, followed by a "USB Disconnected" chime. This is normal and is due to the DFU.
3. In the Tools menu, select the COM port that is labeled (Maple Mini)
4. Click the Upload button and wait 5 seconds after it says Upload Complete before powering down the board and removing USB
<p align="center">
  <img src="https://github.com/radensb/eZ_Navi-Delete/blob/master/img/support/bringup/ez_flash_complete.png" width="1080" alt="accessibility text">
</p>

At this point, the board is programmed!

# Updating Bluetooth Firmware
The eZ Navi-Delete has an optional Bluetooth interface and MODE setting slide switch. When the board powers up with slide switch is in the "APP" position, the eZ Navi-Delete runs the project code. When the board powers up with the slide switch in the "TEST" position, the Bluetooth enters test mode and eZ Navi-Delete runs a subroutine that allows the Bluetooth module to interface with the USB port. This allows the Firmware Update tool to directly access the Bluetooth module and upload new MFG firmware updates.

To update the firmware, follow the steps below (UPDATE WITH IMAGES):
1. Download the [ISupdate Firmware Update Tool](https://microchipdeveloper.com/local--files/ble:rn4870-app-example-fw-upgrade/isupdate.exe)
2. Download the [Bluetooth module current firmware](https://www.microchip.com/wwwproducts/en/RN4870)
3. Slide the SW1 switch to "TEST" and power up the eZ Navi-Delete board
4. Plug the USB into a PC and use the Device Manager to find the COM port
5. Set the fields outlined below as shown
6. Click "Connect" and ensure it says "Port connect -> COMX" (where X is your COM port as shown in Device manager)
7. Click "Browse" and select all the files under the <> directory from the Bluetooth Firmware zip file
8. Click "Update"
9. Once complete, click "Disconnect"
10. Power off the eZ Navi-Delete board
11. Slide SW back to the "APP" position

Once the board is powered up again, it will run the project code and the Bluetooth module will be running its new firmware. To check the firmware that is running on the Bluetooth module (OPTIONAL), do the following:
1. Slide the SW1 switch to "TEST" and power up the eZ Navi-Delete board
2. Plug the USB into a PC and use the Device Manager to find the COM port
3. Open a serial terminal and use the settings defined above to connect
4. Enter command mode by sending three "$" signs ($$$). If successful, a "CMD>" prompt will display
5. press 'v' and hit ENTER to display the Bluetooth module version information. It should match the version you just flashed.
6. Disconnect the COM port
7. Power off the eZ Navi-Delete board
8. Slide SW back to the "APP" position

# Powering up the eZ Navi-Delete
There are three ways to power up the eZ Navi-Delete board. **The recommended way is to apply 12V power to the ACC pin of the Universal Adapter Connector** as this is how the board normally gets powered. Alternatively, 12V can be applied to the ACC on the User I/O connector as they share the same power connections. Lastly, the board can be powered from 3.3V directly on the ST-Link header.

## Using the 20-pin Universal Adapter Connector ***RECOMMENDED**
This is the 20-pin connector that the [Universal Adapter Harness](https://github.com/radensb/eZ_Navi-Delete/wiki/3%29-Universal-Adapter-Wiring-Harness) plugs into. Applying 12V to ACC and GND will power up the board. It is recommended to buy an additional 20-pin MATE-N-LOK connector and additional socket contacts to make a simple power connector for this interface. See example below:
<p align="center">
  <img src="https://github.com/radensb/eZ_Navi-Delete/blob/master/img/support/bringup/power_universal.png" width="1080" alt="accessibility text">
</p>


## Using the 16-pin User I/O Connector
The ACC and GND connections on the User I/O is the same as the Universal Adapter Connector. A simple power connector can be made for this interface just like the 20-pin Universal Adapter connector. See example below.
<p align="center">
  <img src="https://github.com/radensb/eZ_Navi-Delete/blob/master/img/support/bringup/power_user.png" width="1080" alt="accessibility text">
</p>


## Using the ST-Link Header
**This is the most risky approach and not recommended** unless you intend to power the board for programming using a custom header and know exactly what you are doing. **This allows the 3.3V net to be powered directly and does not have any reverse voltage or over voltage protection. Damage of the board and its components will occur if power is not provided correctly.**
<p align="center">
  <img src="https://github.com/radensb/eZ_Navi-Delete/blob/master/img/support/bringup/power_stlink.png" width="1080" alt="accessibility text">
</p>
