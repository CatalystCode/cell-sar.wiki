This project aims to use consumer-level components to construct a cellular location sensor for use by Search and Rescue teams to find people who are lost in areas with little to no cellular reception.

**This project is presently still in an alpha phase. While the code and designs are made publicly available for ambitious developers, improvements are still being made every day, and this software, as-is, may not be adequate for mainstream use.**

### [Hardware](https://github.com/CatalystCode/cell-sar/wiki/Hardware-Setup)
+ A [Raspberry Pi 3](https://www.raspberrypi.org/products/raspberry-pi-3-model-b/) or better/similar
+ A [Nuand bladeRF x40](https://www.nuand.com/blog/product/bladerf-x40/)
+ A drone or other device to transport the sensor hardware (the controller/pilot software is originally built for the DJI Matrice 100 and 600 models)
+ A case to hold the sensor equipment (this repository will contain CAD drawings to 3D-print a case that will hold the Raspberry Pi 3B and bladeRF x40)

### Software (this repository)
+ Fork of [YateBTS](https://yatebts.com/) (which includes bladeRF x40 patches from [EvilBTS](https://www.evilsocket.net/2016/03/31/how-to-build-your-own-rogue-gsm-bts-for-fun-and-profit/) and [SubversiveBTS](https://blog.strcpy.info/2016/04/21/building-a-portable-gsm-bts-using-bladerf-raspberry-and-yatebts-the-definitive-guide/))
+ Cellular tracking automation scripts for YateBTS (JavaScript)
+ Controller/pilot application for DJI drone
+ Integration application for linking YateBTS telemetry with the DJI controller