Atheros Wi-Fi NIC calculates CSI for every correctly received HT sounding packet. So, we need a receiver to calculate CSI and a sender to transmit HT sounding packets. Don't worry about the HT sounding packet if you don't know what it is and don't know how to transmit such packets. We have forced the device that installed our tool to open the sounding flag for every HT packet it sends. That's also the reason why we require both the sender and receiver must install our tool. 

The sender and receiver can be configured to work in three different modes. Details about each mode is given in following sections.

##  AP-Client Mode
We can know from the name that the sender and receiver are configured to work in AP mode and Client mode. The following figure demonstrates a Wi-Fi network with one AP and multiple Clients. The AP can only talk with one client at a time. The sender can be either the AP or the client. 

![Menuconfig1](http://pdcc.ntu.edu.sg/wands/Atheros/images/APClientMode.png)

 ## Broadcast Mode


![Menuconfig1](http://pdcc.ntu.edu.sg/wands/Atheros/images/BroadcastMode.png)

 ##  Injector Monitor Mode
![Menuconfig1](http://pdcc.ntu.edu.sg/wands/Atheros/images/InjectorMonitorMode.png)