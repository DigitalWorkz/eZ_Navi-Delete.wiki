# eZ Navi-Delete PWA's
DIY with surface mount components isn't for everyone. So, to make this project more accessible to others, I am making available preassembled PWA's.

The boards will be loaded with a 'Base Configuration' that includes everything except Bluetooth. The Bluetooth installation requires SMD soldering and may not be feasible for everyone so I am including it as an add-on option that I will acquire and install. This enables me to provide the boards as cost effectively as possible since Bluetooth may not be needed depending on the application and is a costly part to have installed and never used.

eZ Navi-Delete PCB's are standard 62 mil thick and fabricated with FR-4 material. Where possible, selected components are automotive grade.

All boards will be thoroughly tested and come programmed with the USB bootloader that allows programming firmware over the USB port so that no programming interfaces are needed. See the [eZ Navi-Delete bring up page](https://github.com/radensb/eZ_Navi-Delete/wiki/eZ-Navi-Delete-Bring-Up) for details.


## How to Purchase an eZ Navi-Delete PWA
[The eZ Navi-Delete boards are available on Tindie](https://www.tindie.com/products/radensb33/ez-navi-delete/). The boards are available in the base configuration (no Bluetooth) and Bluetooth Configuration for this first rev (v1.0a) ***ONLY***. The Bluetooth modules are a bit more difficult to install and takes considerably more time than I thought when doing it as a second operation. I am also worried about yield from board to board. It seems like most people wanted that feature anyway, so this will become standard in future builds (HW 1.0b).

### Current Hardware Availability Status
Many have been asking and and I appreciate your patience as I work this activity in my limited free time. I will try to make these boards available as long as there is interest. Unfortunately, with the microchip shortage issues, availability at my target pricing may not be feasible. I will be working with my assembler to try to maintain the price points. 

**History:**
* 2/18/23: Production has started on v2.0a boards! (finally)
* 9/13/21: Manufacture of 2.0a is still delayed due to component availability. 
* 8/08/21: Revision v2.0a completed and design files sent for quote.
* 5/10/21: Started revisions for v2.0a (TE Connectivity to Molex connectors) 
* 4/22/21: Tindie approved!
* 4/21/21: Still waiting for Tindie to approve the listing... 
* 4/18/21: Activated Tindie store (finally).
* 3/30/21: Complete testing of remaining 9 boards and launch v1.0a Tindie page
* 2/19/21: Completed development of board test FW and started testing with v1.0a HW
* 2/03/21: Started development of board test FW
* 1/29/21: Developed test procedure and checkout sheet documentation 
* 1/25/21: Manual testing of Lab Queen (including programming SMT32 and updating BT module FW)
* 1/15/21: Received v1.0a hardware   

Check back to this section for the active Tindie link. See the configuration details below and send questions to:
eznavidelete[at]gmail[dot]com.

<h3>

```diff
-! DISCLAIMER: THIS IS CUSTOM HARDWARE AND SOFTWARE PROJECT. USE AT YOUR OWN RISK !-
```
</h3>
  
# HW 1.0a (first 10 boards produced)

## eZ Navi-Delete Base Configuration
The board is loaded with all SMD components (except select Bluetooth components) and all connectors.

<p align="center">
  <img src="https://github.com/radensb/eZ_Navi-Delete/blob/master/img/pwa/baseConfigurationPWA.png" width="480" alt="accessibility text">
</p>

It excludes the following, which can be purchased separately here if you wish to add them yourself:
* [Bluetooth module](https://www.digikey.com/en/products/detail/microchip-technology/RN4871-I-RM130/9342104)
* [Bluetooth mode selector switch](https://www.digikey.com/en/products/detail/c-k/PCM12SMTR/1640112)

## Bluetooth Add-on (+$25 installed)
This add-on includes the Bluetooth module and Bluetooth mode selector switch installation. This enables Bluetooth connectivity for those wishing to bypass USB OTG hardware in builds that plan to use a software app to control the system. The mode switch allows the Bluetooth module firmware to be [uploaded via the eZ Navi-Delete USB port](https://github.com/radensb/eZ_Navi-Delete/wiki/eZ-Navi-Delete-Bring-Up#updating-bluetooth-firmware).

<p align="center">
  <img src="https://github.com/radensb/eZ_Navi-Delete/blob/master/img/pwa/bluetoothAddon.png" width="480" alt="accessibility text">
</p>

# HW 1.0b (Repo Version Only)
## eZ Navi-Delete W/ Bluetooth
This version just had come cosmetic updates to the silkscreen to correct come typos. It was intended to be produced, but desired changes were made that became v2.0a.

<p align="center">
  <img src="https://github.com/radensb/eZ_Navi-Delete/blob/master/img/pwa/hw1p0b_PWA.png" width="480" alt="accessibility text">
</p>

# HW 2.0a (Future Production)
This version replaced the original TE Connectivity connector system with the Molex Micro-Fit 3.0 connector system, which premade pigtails can be purchased. Also, additional ESD protection was added to the USB, I2C, and steering wheel control ports.

<p align="center">
  <img src="https://github.com/radensb/eZ_Navi-Delete/blob/master/img/pwa/hw2p0a_PWA.png" width="480" alt="accessibility text">
</p>


# eZ Navi-Delete PCB's Only
If you would rather keep this as a true DIY project, the bare PCB's are available. Using the gerbers and parts BOM in the repo, a solder stencil component kit can be purchased for home assembly of a board. Or, anyone can simply send the current repo gerbers to a fab house of their preference and get PCB's made themselves.

Purchasable PCB's are available direct from a OSH Park. Below are links to purchasable board fabs:

* [eZ Navi-Delete](https://oshpark.com/shared_projects/hYJVzbc7)
* 2009 Harness Adapter for HW 2.0a (Coming Soon)
* 2010+ Harness Adapter for HW 2.0a (Coming Soon)

This provides a 'shopping cart' like experience to get a board and seems like the best option if the design changes and matures in any way to keep current stuff available.
