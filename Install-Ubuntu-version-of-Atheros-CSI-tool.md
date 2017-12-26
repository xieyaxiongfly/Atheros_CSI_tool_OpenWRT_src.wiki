
Our tool can be installed on all Ubuntu system (we have tested 12.04 and 14.04). But our tool requires Atheros WiFi NIC to function correctly. So make sure you have Atheros Wi-Fi NIC on your PC or Laptop.

Essentially, our tool is a modified kernel. You need to compile the kernel first and then install it on your system. 

## Compile the kernel

### Prepare

We need to install some necessary packages before downloading and installing our modified kernel. We first install git to download the latest version of Atheros-CSI-Tool.
     
     $ sudo apt-get install git

Some packages are need for successful running of "make menuconfig"

     $ sudo apt-get install libncurses5-dev libncursesw5-dev 

Finally, install some packages for compiling the Hostapd. 

     $ sudo apt-get install libnl-dev libssl-dev 

Download the kernel source code by:

     $ git clone https://github.com/xieyaxiongfly/Atheros-CSI-Tool.git

### Configure, compile and install
When it finished, you should find a folder named "Atheros-CSI-Tool L". Enter it and we will be in the folder
"~/Atheros/Atheros-CSI-Tool/". Next step is to configure the kernel and generate the ".config" file. Run the
following command in this folder: 

      $ make menuconfig

We will use the default config provided by the kernel. Next, compile and install kernel modules.

      $ make -j16
      $ make modules
      $ sudo make modules_install
      $ sudo make install 

Note here that the "-j16" is used for accelerating the compiling process. The number "16" is select according
to the number of your CPU-core. Generally, 2 times of your CPU-core. 

Finally, reboot the system.

      $ sudo reboot

We are done! You have implemented our customized Linux Kernel 4.1.10. Run the following command to
check your kernel version. 

      $ uname -r 

If the output is "4.1.10+", then your installation is successful.