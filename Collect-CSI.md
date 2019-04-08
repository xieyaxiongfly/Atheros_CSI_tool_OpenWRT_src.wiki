Atheros Wi-Fi NIC calculates CSI for every correctly received HT sounding packet. So, we need a receiver to calculate CSI and a sender to transmit HT sounding packets. Don't worry about the HT sounding packet if you don't know what it is and don't know how to transmit such packets. We have forced the device that installed our tool to open the sounding flag for every HT packet it sends. That's also the reason why we require both the sender and receiver must install our tool. 

The sender and receiver can be configured to work in three different modes. Details about each mode is given in following sections.

##  AP-Client Mode
We can know from the name that the sender and receiver are configured to work in AP mode and Client mode. The following figure demonstrates a Wi-Fi network with one AP and multiple Clients. The AP can only talk with one client at a time. The sender can be either the AP or the client. 

![Menuconfig1](https://wands.sg/research/wifi/AtherosCSI/images/APClientMode.png)

From above figure, we could see that the AP or client can be a Wi-Fi router with OpenWRT system or Desktops with Ubuntu. Setting up an AP on Ubuntu and OpenWRT is different.

### Set up AP on Ubuntu 
Actually, there are plenty of tutorials on setting up AP on Ubuntu. I found a [pretty good one](https://askubuntu.com/questions/180733/how-to-setup-an-access-point-mode-wi-fi-hotspot) from Google. I will briefly introduce how to set up AP using Hostapd, which is an open-source software. 

Download the source code by:

    $ git clone https://github.com/xieyaxiongfly/Atheros-CSI-Tool-UserSpace-APP.git 

When it finished, you should find a folder named "Atheros-CSI-Tool -UserSpace-APP". Enter Hostapd file folder: "~/Atheros/Atheros-CSI-Tool-UserSpace-APP/hostapd-2.5/hostapd/". Compiling the source code:

    $ make

If the compiling process succeeds, the Hostapd software is ready. Next, we need to configure the Wi-Fi interface. Use "ifconfig" to find the interface name of your WiFi card, e.g., "wlan0". Then, edit the file "/etc/network/interfaces" by entering:
    
    auto wlan0
    iface wlan0 inet static
    address 10.10.0.1
    netmask 255.255.255.0
 
We also need to install a DHCP server to automatically assign IP addresses for the WiFi clients, e.g., ISC DHCP server,
and it can be installed using the following command:

    $ sudo apt-get install isc-dhcp-server 

Change the default interface of ISC-DHCP-Server to the WiFi card. Edit the file "/etc/default/isc-dhcp-serve"
and set INTERFACES:

     INTERFACES="wlan0" 

Edit the DHCP server configuration file "/etc/dhcp/dhcpd.conf".

    #option definitions common to all supported networks…
    #option domain-name “example.org”;
    #option domain-name-servers ns1.example.org, ns2.example.org;
    #default-lease-time 600;
    #max-lease-time 7200; 

At the end of the file, add: 

    subnet 10.10.0.0 netmask 255.255.255.0 {
    range 10.10.0.2 10.10.0.16;
    option domain-name-servers 8.8.4.4, 208.67.222.222;
    option routers 10.10.0.1;
    } 

There is a batch script file named "start_hostapd.sh" in "~/Atheros/Atheros-CSI-Tool-UserSpaceAPP/hostapd-2.5/hostapd/".
Run it to start the Hostapd.
 
### Set up AP on OpenWRT
Setting up AP on OpenWRT is much easier since Wi-Fi routers is natually an AP!! We can use [LuCI](http://luci.subsignal.org/trac) to set the AP. First, connect your Laptop or PC as follows:

![Menuconfig1](https://wands.sg/research/wifi/AtherosCSI/images/RouterConnect.png)

After the connection is built, open your web browser and enter 192.168.1.1. The LuCI should look like:

![Menuconfig1](https://wands.sg/research/wifi/AtherosCSI/images/luci1.png)

Enter the wireless section. We can add a wireless interface for radio-0 as shown in the following figure.

![](https://wands.sg/research/wifi/AtherosCSI/images/luci2.png)

We can then configure parameters of the AP we setup, including the channel, name, bandwidth and so on. 
 
![Menuconfig1](https://wands.sg/research/wifi/AtherosCSI/images/luci3.png)

After that, the AP is ready as demonstrated by following figure.

![](https://wands.sg/research/wifi/AtherosCSI/images/luci4.png)

### Associate with AP
The clients must associate with the AP we have set up. On Ubuntu, we can use the network manager to associate with AP. The details are not covered here. 

On OpenWRT, we can use LuCI to associate AP. First of all, we can scan all channels and find the available APs:

![Menuconfig1](https://wands.sg/research/wifi/AtherosCSI/images/luci5.png)

We can select AP we want to associate from the scan result. 

![Menuconfig1](https://wands.sg/research/wifi/AtherosCSI/images/luci6.png)

 ## Broadcast Mode
In AP-Client Mode, when the AP talks, only one client can hear the packet and calculate CSI. In Broadcast Mode, when the AP talks all clients can overhear the packets transmitted by AP and calculate CSI simultaneously. The configuration of Broadcast Mode is the same with AP-Client Mode except that the MAC addresses of all clients are configured to be the same. Below is the detailed steps of setting up Broadcast Mode.

![Menuconfig1](https://wands.sg/research/wifi/AtherosCSI/images/BroadcastMode.png)

First of all, set up an AP and associate all clients with the AP following the steps we have introduced above. Next, change the MAC address of clients:

     $ ifconfig wlan0 down
     $ ifconfig wlan0 hw ether 01:F0:A1:98:42:41
     $ ifconfig wlan0 up

Start the recvCSI at all clients. Send packets with sendData to the MAC address "01:F0:A1:98:42:41" at the AP. All clients will be able to collect CSI simultaneously. 



 ##  Injector Monitor Mode
In all previous modes, we have classified the devices into AP and clients. We need to set up a network between AP clients by associating all clients with the AP we have set up. In Injector Monitor Mode, we don't differentiate devices and we don't set up a wireless network between devices. One or many devices inject packets into the wireless media and other devices overhear the injected packets and calculate CSI of the packets.

**NOTE** Currently, we support Injector mode on OpenWRT system. Injector on Ubuntu is still under test.

![Menuconfig1](https://wands.sg/research/wifi/AtherosCSI/images/InjectorMonitorMode.png)

To set up such a mode, we first need to unify the MAC addresses of all devices using the commands given above. For example, in above figure, we set the MAC addresses of all devices to "01:F0:A1:98:42:41".

Next, remove the wlan0 interface and add monitor interface (sudo is needed on Ubuntu). 

    $ iw phy phy0 interface add mon0 type monitor
    $ iw dev wlan0 del
    $ ifconfig mon0 up
    $ iw dev mon0 set freq 2437

Now, we have add a monitor interface "mon0" on every device and set their central frequency to 2437 (you can change this). Next, lets select one or many devices as the injector to inject packets. On OpenWRT, inject packet by：

    $ injector -i mon0 -c 6HT20 -m 0 -n 100 -d 1000

Here, "-i" means the interface; "-c" means channel and "6HT20" means channel 6 with HT20 mode; -m means modulation index; -n means the number of packet we are going to transmit; "-d" means the delay between packets in _ms_.

