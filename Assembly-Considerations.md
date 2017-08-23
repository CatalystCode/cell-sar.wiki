![Hardware Example Setup](https://github.com/CatalystCode/cell-sar/blob/master/ExampleSetup.png)

See above for an example on connecting all the hardware from the [bill of materials](https://github.com/CatalystCode/cell-sar/wiki/Bill-of-Materials).

Note that a USB 3.0 A-B cable is used despite the USB ports on the Raspberry Pi 3B being 2.0 only. This is a known mismatch.

SMA extensions plus SMA Female to RP-SMA Female couplers are used to connect the antennas to the bladeRF. How other implementations may mount their antennas will vary, however it is strongly recommended to keep the wires between the bladeRF and the antennas as short as possible to avoid loss of transmission power.

*Note:* When looking for antennas, it's likely you'll find 2-part antennas with SMA connectors off their base. These have stick antennas (like the image above) that connect with RP-SMA connectors into a (usually magnetic) base. This base then has an SMA cable to the radio. In this example, we removed the bases from the antennas and used SMA-RPSMA couplers instead, to save on cable length.