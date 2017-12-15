## Hardware requirements
To install OpenWRT version of Atheros CSI tool, you must have a device that runs OpenWRT system. [OpenWRT](https://openwrt.org/) is an open source project for embedded operating system based on Linux, primarily used on embedded devices to route network traffic ([Wikipedia](https://en.wikipedia.org/wiki/OpenWrt)). 

Most Wi-Fi routers we use in our daily life can be reflashed with OpenWRT system, although its original system is provided by different vendors. To check whether your hardware is compatible with OpenWRT, please check the [TableOfHardware](https://wiki.openwrt.org/toh/start).

One more thing you need to make sure about is that the Wi-Fi NIC cards of your hardware are capable of calculating CSI. That means that your Wi-Fi card must be Atheros 802.11n Wi-Fi card. But not of Atheros 802.11n Wi-Fi NIC supports CSI extraction. According to our experience, AR93xx, AR94xx, and AR95xx are all capable of CSI extraction (AR9331 is not included in the list). 

We also confirmed that some versions of Atheros 802.11ac Wi-Fi SoC are also compatible with Atheros CSI tool. We have confirmed that QCA9558 works. We want to note here that: 1, those 802.11ac SoCs must work in 802.11n mode to extract CSI; 2, not all of 802.11ac SoC are compatible with our tool. The rational underneath is that only those 802.11ac SoCs that use ath9k driver in 802.11n mode, is compatible with our tool.

 
