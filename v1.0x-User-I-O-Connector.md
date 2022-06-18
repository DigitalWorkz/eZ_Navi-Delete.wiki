The user out connector is a breakout for all the useful signals coming in from the factory harness connector via the Universal Wiring Harness Adapter. It can provide easy access to the power nets, as well as signals used with aftermarket stereo peripherals (microphone, reverse for rear view camera, parking break, and speed signals).

### User Out Pinout:

<p align="center">
  <img src="https://github.com/radensb/eZ_Navi-Delete/blob/master/img/wiring/eZNaviDelete_UserOutConnectorJ5.png" width="1080" alt="accessibility text">
</p>

* The Accessories, Ignition, and Battery nets are broken out here but should not be used for high current devices!

* The factory wiring can be used to run an aftermarket microphone using the Mic Sig and Mic GND connections. Mic Vcc is used in the factory microphone and typically not needed in aftermarket installations.

* Aftermarket stereos typically have connections for the Parking Break state, Speed Sensor, and Reverse, which can be accessed here.

* The main CAN bus and eZ Navi-Delete's i2c signals are broken out for future expandability.

* The illumination ± are broken out for ease of accessibility in case they ever become useful in the future. These signals also go to the base model AC Dial Control Module to control its lighting.

***Note:** The reverse signal on this connector is sourced directly from a 10A fuse to the battery and can be used to power a rear view camera directly. Simply tee this output and run it to the stereos "Reverse" input to trigger the rear view camera mode and to the rear view camera power. Most aftermarket rear view camera kits contain a cable for the video signal (that needs to be run from the rear view camera to the stereo) which also contains an embedded wire for the reverse signal. This embedded wire can be used to deliver the camera power from the reverse output.

Alternatively, the camera can be wired in the traditional fashion by powering it from the reverse lamp signal. In this case, the reverse signal from the User Out connector can just go to the stereos "Reverse" input to trigger the rear camera view mode.