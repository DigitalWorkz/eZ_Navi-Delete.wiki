# Overview
Version 2.0 of the eZ Navi-Delete attempts to greatly alleviate the custom wiring and crimping required to make the adapter cables for v1.0 hardware. This is done using standard Molex connector pigtails that are premade and readily available online and a custom PCB with board mounted connectors that are simply soldered in place. Two pigtails are wired together which are either soldered or use simple barrel crimps so that there are Molex connectors on both ends. This connection was designed to be 1:1 so that simple matching of the top and bottom row wire colors are all that is needed. This connects the factory harness adapter boards to the eZ Navi-Delete board.

### Assembly
**SOLDERING REQUIRED!** Be sure to mind the silk screen to place the connectors on the proper side of the board! The 40-pin TE Connectivity connector and Molex connectors are on opposite sides. **Note: there are pin signal labels on the board that should always be readable with parts installed.** Use #4-20 self tapping screws to secure the 40-pin TE Connectivity connector. Then, solder all the connector connections. There are two types of 12-pin Molex connectors that are compatible with the Factory harness Adapter PCB. One style uses solder tabs to mount the connector and the other uses plastic tabs that snap to the board. This was done so that a wider range of connectors could be used based on availability. If using the solder tab mounting version, be sure to solder the tabs.

The 12V external power jack is optional and only really desirable if you plan on developing on the platform on a workbench. It does not serve much purpose when installed in the vehicle.

**Make sure that you use insulation on the bottom of the PCB to prevent the soldered connector pins from coming in contact with any exposed metal framing!**

### Common 12-Pin Pinout
Since there are two version of the factory wiring (based on model year), there are two options available. Both options use the same wiring pinout from the Factory Harness Adapter to the eZ Navi-Delete board.
<p align="center">
  <img src="https://github.com/DigitalWorkz/eZ_Navi-Delete/blob/master/img/wiring/2p0a/FactoryHarnessAdapter_12-pin_pinout.png" width="800" alt="accessibility text">
</p>

## 2009 Model Year with 40-pin Factory Harness
For the 2009 370Z's with navi, all the signals that the eZ Navi-delete needs to operate are on one 40-pin connector. These signals are bundled together into the 12-pin interface used by the eZ Navi-Delete board.

The 2009 harness adapter board is illustrated below.
<p align="center">
  <img src="https://github.com/DigitalWorkz/eZ_Navi-Delete/blob/master/img/wiring/2p0a/2009_harnessAdapter.png" width="1080" alt="accessibility text">
</p>

**Board Parts:**
* [2009 eZ Navi-Delete Adapter PCB](https://oshpark.com/shared_projects/GAnk986a)
* [TE Connectivity 1318384-2](https://www.digikey.com/en/products/detail/te-connectivity-amp-connectors/1318384-2/2273492) (Qty 1)
* [Molex 0430451221](https://www.digikey.com/en/products/detail/molex/0430451221/1635028) (Qty 1)
   * [0430451201 (alternate with plastic snap clips)](https://www.digikey.com/en/products/detail/molex/0430451201/3044581)
* [RAPC722X (optional)](https://www.digikey.com/en/products/detail/switchcraft-inc/RAPC722X/804747) (Qty 1)
   * Or equivalent 
* [2” diameter heat shrink](https://www.digikey.com/en/products/detail/sumitomo-electric-interconnect-products-inc/A2-2-CLEAR-4FT/13170767) (Qty ~2")
   * Or equivalent 
* [#4-20 Self tapping screws](https://www.fastenal.com/product?query=11112776&fsi=1) (Qty 2)
   * Or equivalent 
* [12-pin Male Molex pigtails](https://www.aliexpress.com/item/3256801843724035.html) (Qty 2)
   * Or equivalent
   * Optionally, the connector on the adapter board is not needed and the wires from the 12-pin pigtail that plugs into the eZ Navi-Delete board can be soldered directly to the adapter board. this eliminates the need for one 12-pin pigtail and one Molex 0430451221 connector.

### The 2009 Harness Adapter Board Wiring Diagram
<p align="center">
  <img src="https://github.com/DigitalWorkz/eZ_Navi-Delete/blob/master/img/wiring/2p0a/2009_harnessAdapterDiagram.png" width="1080" alt="accessibility text">
</p>


## 2010+ Model Years with 32-pin Factory Harness
For the 2010+ 370Z's with Navi, most of the signals that the eZ Navi-delete needs to operate are on one 32-pin connector. The missing connections include 12V Accessories, Battery, and Ground (GND). Fortunately, these signals are easily tapped into elsewhere, like in the stereo adapter harness that connects the aftermarket stereo to the factory wiring harness. Due to this difference, the 2010+ version of the Factory Harness Adapter PCB has an additional 4-pin Molex connector to bring these power nets in.

<p align="center">
  <img src="https://github.com/DigitalWorkz/eZ_Navi-Delete/blob/master/img/wiring/2p0a/2010_harnessAdapter.png" width="1080" alt="accessibility text">
</p>

**Board Parts:**
* [2010+ eZ Navi-Delete Adapter PCB](https://oshpark.com/shared_projects/7MTNlgnS)
* [TE Connectivity 1318745-2](https://www.digikey.com/en/products/detail/te-connectivity-amp-connectors/1318745-2/2273502) (Qty 1)
* [Molex 0430451221](https://www.digikey.com/en/products/detail/molex/0430451221/1635028) (Qty 1)
   * [0430451201 (alternate with plastic snap clips)](https://www.digikey.com/en/products/detail/molex/0430451201/3044581)
* [Molex 0430450421](https://www.digikey.com/en/products/detail/molex/0430450421/1635024) (Qty 1)
   * [0430450401 (alternate with plastic snap clips)](https://www.digikey.com/en/products/detail/molex/0430450401/2405197)
* [RAPC722X (optional)](https://www.digikey.com/en/products/detail/switchcraft-inc/RAPC722X/804747) (Qty 1)
   * Or equivalent 
* [2” diameter heat shrink](https://www.digikey.com/en/products/detail/sumitomo-electric-interconnect-products-inc/A2-2-CLEAR-4FT/13170767) (Qty ~2")
   * Or equivalent 
* [#4-20 Self tapping screws](https://www.fastenal.com/product?query=11112776&fsi=1) (Qty 2)
   * Or equivalent 
* [12-pin Male Molex pigtails](https://www.aliexpress.com/item/3256801843724035.html) (Qty 2)
   * Or equivalent
   * Optionally, the connector on the adapter board is not needed and the wires from the 12-pin pigtail that plugs into the eZ Navi-Delete board can be soldered directly to the adapter board. this eliminates the need for one 12-pin pigtail and one Molex 0430451221 connector.
* [4-pin Male Molex pigtails](https://www.aliexpress.com/item/3256801843724035.html) (Qty 1)
   * Or equivalent
   * Optionally, the connector on the adapter board is not needed and the wires from the 12-pin pigtail that plugs into the eZ Navi-Delete board can be soldered directly to the adapter board. this eliminates the need for one 4-pin pigtail and one Molex 0430450421 connector.

The pinout for the additional 4-pin connector is shown below:
<p align="center">
  <img src="https://github.com/DigitalWorkz/eZ_Navi-Delete/blob/master/img/wiring/2p0a/FactoryHarnessAdapter_4-pin_pinout.png" width="480" alt="accessibility text">
</p>

### The 2010+ Harness Adapter Board Wiring Diagram
<p align="center">
  <img src="https://github.com/DigitalWorkz/eZ_Navi-Delete/blob/master/img/wiring/2p0a/2010_harnessAdapterDiagram.png" width="1080" alt="accessibility text">
</p>
