# eZ Navi-Delete PWA's
DIY with surface mount components isn't for everyone. So, to make this project more accessible to others, I am exploring the option to provide preassembled PWA's. The boards I plan to receive will be loaded with a 'base configuration' that supports the basic operations. Additional 'options' can be requested as add-ons, which I will install. This enables me to provide the boards as cost effectively as possible. Simply provide the desired add-ons that you need to support your build!

eZ Navi-Delete PCB's are standard 62 mil thick and fabricated with FR-4 material. Where possible, selected components are automotive grade.

All boards will come programmed with the USB bootloader that allows programming firmware over the USB port as well as the current eZ Navi-Delete firmware, so no additional programming tools or interfaces are needed. See the [eZ navi-Delete bring up](https://github.com/radensb/eZ_Navi-Delete/wiki/eZ-Navi-Delete-Bring-Up) page for details.

## Base Configuration - $XXX.XX
This is the cheapest option. The board is loaded with all SMD components, Universal connector, User I/O connector, and USB connector. This configuration would support a build that was intended to use the USB to communicate with an APP for control and not use the steering wheel controls.

It excludes the following:
* Bluetooth module
* Bluetooth mode selector switch
* Dial Control Connector
* Steering Wheel Switch Connector
* M72 Connector

## Option 1 - Bluetooth (+$XX.XX)
Option 1 add-on includes the Bluetooth module and Bluetooth mode selector switch installation. This enables Bluetooth connectivity for those wishing to bypass USB OTG hardware in builds that plan to use a software app to control the system. The mode switch allows the Bluetooth module firmware to be updated via the eZ Navi-Delete USB port.

## Option 2 - Dial Control (+$XX.XX)
Option 2 add-on includes the 6-pin J6 connector installation. This enables connectivity of a base model 370Z dial control module for those wishing to have physical controls and use COTS aftermarket stereo equipment and bezels. This can also be used with tablet based installs as it will essentially make your stereo install the same as if it were a non-navi model.

## Option 3 - Steering Wheel Switch Control ($+XX.XX)
Option 3 add-on includes the 4-pin J1 connector installation. This enables connectivity to the factory steering wheel switch network. Using a software app, the buttons can be decoded and used to control a tablet over USB or Bluetooth (if loaded).

## Option 4 - M72 Connector (+$XX.XX)
Option 4 add-on includes the 16-pin J2 (M72) connector installation. This connector connects to the 370Z factory harness to interface to the illumination signals. This would be desirable if using the Dial Control module to control the system so that it would light up with the rest of the car's interior. It would typically only be excluded if using software based control or attempting to adapt the eZ Navi-Delete to another vehicle. In the case of another vehicle, the Illumination + and - signals are also available on the User I/O connector.

# How to Purchase an eZ Navi-Delete PWA
If you would like a pre-assembled eZ Navi-Delete board, copy the template below in an email, fill it out, and send it to email at gmail dot com.

## Email template

First name:

Last name:

Shipping Address:

Include Option 1? [yes/no]:

Include Option 2? [yes/no]:

Include Option 3? [yes/no]:

Include Option 4? [yes/no]:

Desired temperature units? [F/C]:

Payment method? Currently planning on Paypal.
 

I will follow up with availability and any questions, as well as a final price to ship the desired items.

# PCB's Only
If you would rather keep this as a true DIY project, I am considering making the bare PCB's available. Using the gerbers and parts BOM in the repo, a solder stencil component kit can be purchased for home assembly of a board. Or, anyone can simply send the current repo gerbers to a fab house of their preference and get boards made.

Purchasable PCB's will likely only be available direct from a fab house in a project that I would share vs me stocking and shipping myself. This would provide a 'shopping cart' like experience to get a board and seems like the best option if the design changes and matures in any way to keep current stuff available.

*** More to come *** 
