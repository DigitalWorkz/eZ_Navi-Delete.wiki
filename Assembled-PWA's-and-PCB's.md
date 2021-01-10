# eZ Navi-Delete PWA's
DIY with surface mount components isn't for everyone. So, to make this project more accessible to others, I am exploring the option to provide preassembled PWA's.

The boards I plan to to make available will be loaded with a 'Base Configuration' that includes everything except Bluetooth. The Bluetooth installation requires SMD soldering and may not be feasible for everyone so I am including it as an add-on option that I will acquire and install. This enables me to provide the boards as cost effectively as possible.

eZ Navi-Delete PCB's are standard 62 mil thick and fabricated with FR-4 material. Where possible, selected components are automotive grade.

All boards will come programmed with the USB bootloader that allows programming firmware over the USB port as well as the current eZ Navi-Delete firmware, so no additional programming tools or interfaces are needed. See the [eZ navi-Delete bring up](https://github.com/radensb/eZ_Navi-Delete/wiki/eZ-Navi-Delete-Bring-Up) page for details.

## eZ Navi-Delete Base Configuration - $115
The board is loaded with all SMD components (except select Bluetooth components) and all connectors.

It excludes the following, which can be purchased separately here:
* [Bluetooth module](https://www.digikey.com/en/products/detail/microchip-technology/RN4871-I-RM130/9342104)
* [Bluetooth mode selector switch](https://www.digikey.com/en/products/detail/c-k/PCM12SMTR/1640112)

## Bluetooth Add-on (+$25 installed)
This add-on includes the Bluetooth module and Bluetooth mode selector switch installation. This enables Bluetooth connectivity for those wishing to bypass USB OTG hardware in builds that plan to use a software app to control the system. The mode switch allows the Bluetooth module firmware to be [uploaded via the eZ Navi-Delete USB port](https://github.com/radensb/eZ_Navi-Delete/wiki/eZ-Navi-Delete-Bring-Up#updating-bluetooth-firmware).

# How to Purchase an eZ Navi-Delete PWA
If you would like a pre-assembled and tested eZ Navi-Delete board, send your request to email at gmail dot com.

# eZ Navi-Delete PCB's Only
If you would rather keep this as a true DIY project, I am considering making the bare PCB's available. Using the gerbers and parts BOM in the repo, a solder stencil component kit can be purchased for home assembly of a board. Or, anyone can simply send the current repo gerbers to a fab house of their preference and get boards made.

Purchasable PCB's will likely only be available direct from a fab house in a project that I would share vs me stocking and shipping myself. This would provide a 'shopping cart' like experience to get a board and seems like the best option if the design changes and matures in any way to keep current stuff available.

*** More to come *** 
