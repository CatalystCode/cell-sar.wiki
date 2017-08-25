This project aims to use consumer-level components to construct a cellular location sensor for use by Search and Rescue teams to find people who are lost in areas with little to no cellular reception.

## How Do I Get Started?
1. Get the components listed on the [Bill of Materials](https://github.com/CatalystCode/cell-sar/wiki/Bill-of-Materials)
2. Install SAR on an [existing system](https://github.com/CatalystCode/cell-sar/wiki/Building-on-an-Existing-Platform), on a Raspberry Pi via the [bootstrap script](https://github.com/CatalystCode/cell-sar/wiki/Building-Using-SAR-Bootstrap), or via a [custom-built Raspbian image](https://github.com/CatalystCode/cell-sar/wiki/Installing-With-a-Pre-Rolled-Image)
3. Edit the [ybts.conf](https://github.com/CatalystCode/cell-sar/wiki/YBTS-Configuration-File-(ybts.conf)) file to set cellular band and frequency
4. Edit the [sar.conf](https://github.com/CatalystCode/cell-sar/wiki/SAR-Configuration-File) file to configure sensor parameters for Search and Rescue missions
5. Edit the [UserConfig.txt](https://github.com/CatalystCode/cell-sar/wiki/OCP-Configuration-File) file to configure DJI drone communications
6. Review some of the suggested usage methodologies