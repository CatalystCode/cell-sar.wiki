_All listed amounts are approximations of pricing. This is not a guarantee that this equipment will be available at these costs._

| Equipment | Purpose | Approx. Cost |
| --------- | ------- | ------------ |
| Raspberry Pi 3B | Process radio signals, coordinate communication between sensor and carrier device | ~$40 USD |
| Nuand bladeRF x40 | Full-duplex Software Defined Radio hardware | ~$420 USD |
| 2x 850MHz-sensitive SMA antennas | Antennas for TX/RX ports on bladeRF. Pick frequency response appropriately for required GSM frequencies for region (850MHz is used in the United States) | ~$20 USD per |
| (opt) 2x SMA/RP-SMA Converters | Convert RP-SMA to SMA for antennas, if needed | ~$5 USD per |
| (opt) 2x SMA wires | Attach antennas to bladeRF (use the shortest wires possible for rig's physical config) | ~$5 USD per |
| 6" USB 3.0 A-B | Connect bladeRF to Raspberry Pi 3B | ~$5 USD |

This BoM covers the required hardware for the sensor only. The SAR system as-configured is built for the DJI Matrice series of drones due to their data transit capabilities in the DJI SDK. These devices can be purchased from DJI depending on pricing and flight time requirements.