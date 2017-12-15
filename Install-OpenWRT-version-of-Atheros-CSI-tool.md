## Hardware requirements
To install OpenWRT version of Atheros CSI tool, you must have a device that runs OpenWRT system. [OpenWRT](https://openwrt.org/) is an open source project for embedded operating system based on Linux, primarily used on embedded devices to route network traffic ([Wikipedia](https://en.wikipedia.org/wiki/OpenWrt)). 

Most Wi-Fi routers we use in our daily life can be reflashed with OpenWRT system, although its original system is provided by different vendors. To check whether your hardware is compatible with OpenWRT, please check the [TableOfHardware](https://wiki.openwrt.org/toh/start).

One more thing you need to make sure about is that the Wi-Fi NIC cards of your hardware are capable of calculating CSI. That means that your Wi-Fi card must be Atheros 802.11n Wi-Fi card. But not of Atheros 802.11n Wi-Fi NIC supports CSI extraction. According to our experience, AR93xx, AR94xx, and AR95xx are all capable of CSI extraction (AR9331 is not included in the list). 

We also confirmed that some versions of Atheros 802.11ac Wi-Fi SoC are also compatible with Atheros CSI tool. We have confirmed that QCA9558 works. We want to note here that: 1, those 802.11ac SoCs must work in 802.11n mode to extract CSI; 2, not all of 802.11ac SoC are compatible with our tool. The rational underneath is that only those 802.11ac SoCs that use ath9k driver in 802.11n mode, is compatible with our tool.

## Install OpenWRT

### Install from binary firmware
To install OpenWRT on your device, you need the system firmware. The easiest way to obtain the firmware is to download from here. In this Github folder, you will find many firmware with different names. From this name you can tell which kind of hardware it should be installed on. Just find the one for your own device and download it. 

More specifically, there are two firmware under one name:
* xxxx-squashfs-factory.bin --- it is used when you want to upgrade from the origin system to OpenWRT for the first time.
* xxxx-squashfs-sysupgrade.bin --- it is used when your device has already been flashed with OpenWRT and you want to update the system running on it. 

There are several methods to flash the downloaded firmware to your device. If your device runs the system provided by the vendors, I strongly recommend you to use the web browser. First of all, connect your PC with the router LAN port via ethernet cable. If you are not familiar with the ports configuration of Wi-Fi router, please refer to the following figure. After buiding connection with the router, open your web browser and visit IP "192.168.1.1" (this IP could be differnt with routers. Confirm before the visit). Now, you are actually visitng the WebUI provided by the vendor. Find the "Firmware Upgrade" option and use it to upgrade the firmware.
![Ports configurations of a typical Wi-Fi router](http://pdcc.ntu.edu.sg/wands/Atheros/images/Wi-Firouter.jpg)

If your devices has already been flashed with OpenWRT, you can use the WebUI provided by OpenWRT called [Luci](https://wiki.openwrt.org/doc/techref/luci) to upgrade the firmware. Other method is not covered by this tutorial. You can find them [here](https://wiki.openwrt.org/doc/howto/generic.flashing).

### Install by compiling the source code
We have released all the source code in [Github](https://github.com/xieyaxiongfly/Atheros_CSI_tool_OpenWRT_src). You can compile our modified OpenWRT system. After the compilation, you will get the firmware for your device. Follow the steps described above, you can get your device capable of extracting CSI. 

The detailed steps about how to compile our modified OpenWRT system, please refer to our [user guide](http://pdcc.ntu.edu.sg/wands/Atheros/document/Atheros-CSI-Tool-User-Guide(OpenWrt).pdf).
