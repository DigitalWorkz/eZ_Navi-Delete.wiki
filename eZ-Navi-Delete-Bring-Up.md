# This page is for information on how to bring up a new system from programming the bootloader to updating the Bluetooth firmware.

## Loading the Bootloader
The eZ Navi-Delete project leverages the STM32duino bootloader which allows program code to be uploaded via the USB interface instead of over UART1. This makes uploading and updating the project code very simple as long as the proper driver is installed. Below are the steps to setup the drivers for windows to see the USB interface as a Maple Mini COM port for programs like the Arduino IDE to program to.

* ... UPDATE ME ...

## Flashing the Firmware
One the drivers are installed, the Arduino IDE needs to be configured to compile the code for the 32-bit STM32 microprocessor that runs the eZ Navi-Delete. Then the program code can be compiled and flashed over the USB port.

### Configure the Arduino IDE
Follow the steps below to install the needed Arduino files.
* ... UPDATE ME ...

### Compile and Flash the Program Code
* ... UPDATE ME ...

## Updating Bluetooth Firmware
The eZ Navi-Delete has a Bluetooth interface with a MODE setting slide switch. When the board powers up with slide switch is in the "APP" position, the eZ Navi-Delete runs the project code. When the board powers up with the slide switch in the "TEST" position, the Bluetooth enters test mode and eZ Navi-Delete runs a subroutine that allows the Bluetooth module to interface with the USB port. This allows the Firmware Update tool to diretly access the Bluetooth module and upload new firmware.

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
