Atheros-CSI-Tool is an open source 802.11n measurement and experimentation tool. It enables extraction of detailed PHY wireless communication information from the Atheros WiFi NICs, including the Channel State Information (CSI), the received packet payload, and other additional information (the time stamp, the RSSI of each antenna, the data rate, etc.). 

Atheros-CSI-Tool is built on top of ath9k, which is an open source Linux kernel driver supporting Atheros 802.11n PCI/PCI-E chips, so theoretically this tool is supposed to be able to support all types of Atheros 802.11n WiFi chipsets. We also observe that several Qualcomm Atheros 802.11ac SoCs also support our tool (only works in 802.11n mode). We have tested it on Atheros AR9580, AR9590, AR9344, and QCA9558. Here is the full list of the supported devices. If you have tested it on other types of Atheros NICs, please kindly inform us whether it is successful or let us know the problems that you encounter. 

Atheros-CSI-Tool is open source and all functionalities are implemented in software without any modification to the firmware. Therefore, you are able to extend the functionalities of Atheros-CSI-Tool with your own codes under the GPL license. You are welcome to get back to us with new functionalities contributed to the tool. 

## Key functionality

* Non-grouping, non-compressed CSI reporting. 
     * Non-grouping: Atheros-CSI-Tool reports the CSI value for each subcarrier, i.e., 56 subcarriers for 20MHz channel and 114 subcarriers for a 40MHz channel. 
     * Non-compressed: Atheros-CSI-Tool reports high precision CSI, i.e., 10-bit resolution for both imaginary and real part of the CSI.
* Detailed payload records. 
     * Atheros-CSI-Tool records the payload of every received packet. Atheros-CSI-Tool gives the detailed information about error bits within the packet. A packet is received incorrect, due to CRC check failure or the PHY failures in the NIC. The error type of the packet failure is also recorded.

* Rich status records. 
     * Atheros-CSI-Tool retrieves rich status information about the received packet. The current version retrieves the following information: the channel frequency, the time stamp the packet is received, the transmitted payload length, the payload error type, the data rate, the channel bandwidth, the subcarrier number, the number of transmitting and receiving antenna, the RSSI of the combination of all active receiving chains and the detailed RSSI of each chain.
## Installation
Atheros CSI tool has two versions, for now, namely, OpenWRT version and Ubuntu version. For Ubuntu system, you have to replace the kernel of your Ubuntu with our modified one. For OpenWRT system, you need to reflash your device with the compiled Linux system image. To get more details, please refer to [OpenWRT installation site](https://github.com/xieyaxiongfly/Atheros_CSI_tool_OpenWRT_src/wiki/Install-OpenWRT-version-of-Atheros-CSI-tool) and [Ubuntu installation site](https://github.com/xieyaxiongfly/Atheros_CSI_tool_OpenWRT_src/wiki/Install-Ubuntu-version-of-Atheros-CSI-tool).
