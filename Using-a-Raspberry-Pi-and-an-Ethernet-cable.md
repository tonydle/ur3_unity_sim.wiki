Using a Raspberry Pi and an Ethernet cable is currently our recommended way of setting up a ROS Network for the UR3 Unity Simulation. It provides a low latency network condition (< 1ms), which helps with performance and also does not take up space on your machine.

# Requirements
You will need:
* 1x Raspberry Pi 4 or Raspberry Pi 3B+
* 1x USB-C charging cable for the Pi
* 1x Ethernet cable (CAT6)
* 1x Micro SD Card with at least 8GB of memory
* (Optional) 1x SD Card reader - if your computer does not have a micro SD card slot
* (Optional) 1x Ethernet-to-USB adapter - if your computer does not have an Ethernet port

# Installation

## Installing a custom Ubuntu image onto the Raspberry Pi
1. Download our [Ubuntu image](shorturl.at/dhxzM) for the Raspberry Pi. It comes with pre-installed ROS Kinetic, as well as the required package (file_server from ROS#)
2. Download an SD card image flasher. In the following steps we will be using [balenaEtcher](https://www.balena.io/etcher/)
3. Insert the micro SD card into your PC with the card reader
4. Select the downloaded image and the correct drive by looking at the storage size
5. Click Flash and wait for it to complete
6. Remove the micro SD card from your PC and insert it into the Raspberry Pi

## Starting the Pi and connecting to your PC with the Ethernet cable
1. Plug power into the Raspberry Pi with the USB-C cable
- You can tell that the Raspberry Pi has completed its boot if you see can a "ubiquityrobotXXXX" Wifi network
- First time boot will usually take a bit longer
2. Connect the Raspberry Pi and your PC with the Ethernet cable

## Installing a DHCP server on the Windows PC
1. Download the latest version of [DHCP Server for Windows](https://www.dhcpserver.de/cms/download/)
2. Unzip and run **dhcpwiz.exe**
3. Click Next -> **Choose "Ethernet"** -> Next
4. Enable "DNS (Dynamic Name Service Protocol)" and **enter the address: 255.255.255.0**. Then click Next
5. Choose an IP Address, here we will be using 192.168.2.1-255. **Remember the first 3 numbers in the address (192.168.2.x)**
6. Choose **"1 Year"** for the Lease Time. Then click Next
7. Click on **"Write INI file"**. Then click Next
8. Click Admin -> **Configure** Firewall exceptions
9. Click **Start** to start the DHCP server

## Configuring the Raspberry Pi IP Address
1. Connect to the Raspberry Pi's Wifi (ubiquityrobotXXXX) with password: `robotseverywhere`
2. Open a **Command Prompt** by searching for "cmd.exe" on Windows
3. Log in to the Raspberry Pi by entering `ssh ubuntu@10.42.0.1` then enter password `ubuntu`
- You will need to enter "yes" if this is your first time connecting to the Raspberry Pi
4. 

## Download the latest version of UR3Sim