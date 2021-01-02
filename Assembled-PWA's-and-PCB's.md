# eZ Navi-Delete PWA's
DIY with surface mount components isn't for everyone. So, to make this project more accessible to others, I am exploring the option to provide preassembled PWA's.

The boards I plan to to make available will be loaded with a 'Base Configuration' that supports the basic operations and contains all the surface mount device (SMD) components (except Bluetooth). Additional 'options' can be requested as add-ons, which I will acquire and install at the listed additional cost. The Bluetooth installation requires SMD soldering and may not be feasible for everyone. So, I am including it as an add-on option that I will acquire and install. However, all the excluded connectors are simple, through hole components and it may be more cost effective to purchase and install the ones you require for your build yourself. I don't have these parts on-hand and have to assume that a new order + tax + shipping will be required to get the parts myself. I have links to the parts below from DigiKey and they are usually in-stock. Check [Mouser Electronics](https://www.mouser.com) if they are not. This enables me to provide the boards as cost effectively as possible.

All options below just provide connectivity to use the desired feature. Please check the progress of the project firmware to verify the implementations status of the feature. (Or consider helping implement it yourself!)

eZ Navi-Delete PCB's are standard 62 mil thick and fabricated with FR-4 material. Where possible, selected components are automotive grade.

All boards will come programmed with the USB bootloader that allows programming firmware over the USB port as well as the current eZ Navi-Delete firmware, so no additional programming tools or interfaces are needed. See the [eZ navi-Delete bring up](https://github.com/radensb/eZ_Navi-Delete/wiki/eZ-Navi-Delete-Bring-Up) page for details.

## eZ Navi-Delete Base Configuration - $XXX
The board is loaded with all SMD components, Universal connector, User I/O connector, and USB connector. This configuration would support a build that was intended to use the USB to communicate with an APP for control and not use the steering wheel controls.

It excludes the following, which can be purchased separately here:
* [Bluetooth module](https://www.digikey.com/en/products/detail/microchip-technology/RN4871-I-RM130/9342104)
* [Bluetooth mode selector switch](https://www.digikey.com/en/products/detail/c-k/PCM12SMTR/1640112)
* [Dial control connector (J6)](https://www.digikey.com/en/products/detail/te-connectivity-amp-connectors/3-794677-6/2135602)
* [Steering wheel switch connector (J1)](https://www.digikey.com/en/products/detail/te-connectivity-amp-connectors/3-794679-4/1125643)
* [M72 factory harness illumination connector (J2)](https://www.digikey.com/en/products/detail/te-connectivity-amp-connectors/1318382-2/2054729)

## Option 1 - Bluetooth (+$XX installed)
Option 1 add-on includes the Bluetooth module and Bluetooth mode selector switch installation. This enables Bluetooth connectivity for those wishing to bypass USB OTG hardware in builds that plan to use a software app to control the system. The mode switch allows the Bluetooth module firmware to be [uploaded via the eZ Navi-Delete USB port](https://github.com/radensb/eZ_Navi-Delete/wiki/eZ-Navi-Delete-Bring-Up#updating-bluetooth-firmware).

## Option 2 - Dial Control Connector (J6) (+$XX installed)
Option 2 add-on includes the 6-pin J6 connector installation. This enables connectivity of a [base model 370Z dial control module](https://github.com/radensb/eZ_Navi-Delete/wiki/Base-Model-AC-Control-Module-Wiring-Harness) for those wishing to have physical controls and use COTS aftermarket stereo equipment and bezels. This can also be used with tablet based installs as it will essentially make your stereo install the same as if it were a non-navi model.

## Option 3 - Steering Wheel Switch Control Connector (J1) (+$XX installed)
Option 3 add-on includes the 4-pin J1 connector installation. This enables [connectivity to the factory steering wheel switch](https://github.com/radensb/eZ_Navi-Delete/wiki/Steering-Wheel-Control-Connector) network. Using a software app, the buttons can be decoded and used to control a tablet over USB or Bluetooth (if loaded).

## Option 4 - M72 Factory Harness Illumination Connector (J2) (+$XX installed)
Option 4 add-on includes the 16-pin J2 (M72) connector installation. This connector connects to the 370Z factory harness to interface to the illumination signals. This would be desirable if using the Dial Control module to control the system so that it would light up with the rest of the car's interior. It would typically only be excluded if using software based control or attempting to adapt the eZ Navi-Delete to another vehicle. In the case of another vehicle, the Illumination + and - signals are also available on the User I/O connector.

# How to Purchase an eZ Navi-Delete PWA
If you would like a pre-assembled and tested eZ Navi-Delete board, send your request to email at gmail dot com.

# eZ Navi-Delete PCB's Only
If you would rather keep this as a true DIY project, I am considering making the bare PCB's available. Using the gerbers and parts BOM in the repo, a solder stencil component kit can be purchased for home assembly of a board. Or, anyone can simply send the current repo gerbers to a fab house of their preference and get boards made.

Purchasable PCB's will likely only be available direct from a fab house in a project that I would share vs me stocking and shipping myself. This would provide a 'shopping cart' like experience to get a board and seems like the best option if the design changes and matures in any way to keep current stuff available.

*** More to come *** 
