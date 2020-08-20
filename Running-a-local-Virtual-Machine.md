This guide will show you how to set up a local Virtual Machine (VM) with ROS pre-installed. Once you have a local VM up and running, you can treat it as an Ubuntu machine on your local network. Then follow our guide on [how to install our required ROS# package and connect UR3Sim to the network](https://github.com/tonydle/ur3_unity_sim/wiki/Installing-ROS%23-on-a-local-Ubuntu-machine-and-connect-UR3Sim)

##### Contents
1. [Requirements](#requirements)
2. [Installing a local VM with ROS](#installation)
3. [Installing the required ROS# package and using UR3Sim](#using)

# 1. Requirements<a name="requirements"/>
You will need:
* At least **15 GB** of free disk space
* The VM will use **2 GB** of RAM

# 2. Installing a local VM with ROS<a name="installation"/>
1. Download and install [Oracle VM VirtualBox](https://download.virtualbox.org/virtualbox/6.1.12/VirtualBox-6.1.12-139181-Win.exe)
2. Download [Ubiquity Robotics' VM image](https://cdn.ubiquityrobotics.net/workstation-1.0.1.zip) (4 GB) with ROS pre-installed
3. Unzip to Workstation 1.0.1
#### ⚠️ It will expand to a 10 GB folder, make sure you have enough disk space ⚠️
4. Open Oracle VM VirtualBox, click on **Add** then select **Workstation 1.0.1.vbox**

![vm_start](img/vm_start.jpg)

5. Click **Start** to start the VM, an error message will likely show up. Choose "Change Network Settings"

![vm_error](img/vm_error.jpg)

6. Choose Attached to: "Bridged Adapter", and hit OK

![vm_bridged](img/vm_bridged.jpg)

7. Wait for the Ubuntu VM to boot

![vm_on](img/vm_on.jpg)

# 3. Installing the required ROS# package and using UR3Sim<a name="using"/>
With the VM up and running, your Windows PC will see it as a local Ubuntu machine on the network. Please continue with our guide on [how to install the required ROS# package and connect UR3Sim to the network](https://github.com/tonydle/ur3_unity_sim/wiki/Installing-ROS%23-on-a-local-Ubuntu-machine-and-connect-UR3Sim)