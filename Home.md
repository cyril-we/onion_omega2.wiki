# Installing a custom LEDE OS on the Onion Omega2

## About
The Onion Omega2 comes with a pre-installed Operating System based on OpenWRT.
This wiki is for people who want to build and install their own Linux Operating System into an Omega2.

## Who made this ?

- https://github.com/Submoon
- https://github.com/Marsonge
- https://github.com/whistleauk
- https://github.com/cyril-we

## Note
You need a Linux-based OS on your computer for the following instructions.
We chose to create an LEDE distribution for this so it can be light and boot really fast.

## Step 1 : Downloading LEDE
https://github.com/lede-project/source/releases
Here you can find the latest version of LEDE, download it and unzip it in your computer.

## Step 2 : Configuration
To create a default configuration

`make defconfig`

To create a customized configuration

`make menuconfig`

Then you have to select the right target. The Onion Omega2 processor is a **Mediatek MT7688**.
After that, you can find the Onion Omega2 as a target option.
Then, you can choose which packages you want or not in your OS.

## Step 3 : Building the OS

Use the following command :

`make V=s`

You can add a `-j<number>` at the end to specify the number of jobs (commands) to run simultaneously. If there is more than one -j option, the last one is effective. If the -j option is given without an argument,make will not limit the number of jobs that can run simultaneously.

This part can be very long depending on your computer.

## Step 4 : Connecting to the Omega2
By default, the Omega2 creates a Wifi access point you can access with your computer.
The default password is **12345678**.
Once your connected to the Omega2's wifi, you can use **scp** to transfert the .bin file you just created.

Onion Omega2 default root password is **onioneer** .
 
You can also connect to the Omega2 via USB cable with this command:

`screen /dev/ttyUSB0`

**Note : after upgrading ths OS, the wifi access point needs to be relaunched. Network configuration file also has to be modified.**

The *wireless* file need to have *option disabled '0'* for every config so the wifi access point will work again. 

## Step 5 : Upgrading the Operating System
Go to the folder where you sent your custom .bin file and run 

`sysupgrade <name_of_file>.bin`

This will upgrade the system's OS.

Then run `reboot now`in order to reboot the Omega2 and use your OS.


### Useful links

wiki.onion.io

https://wiki.onion.io/Tutorials/Contents

https://wiki.onion.io/Tutorials/Using-USB-Storage

https://wiki.onion.io/Get-Started

https://wiki.onion.io/tutorials/cross-compile

docs.onion.io

https://docs.onion.io/omega2-docs/the-omega-and-wireless-connectivity.html

https://docs.onion.io/omega2-docs/first-time-setup-command-line.html

others

http://www.brendangrainger.com/entries/13

http://askubuntu.com/questions/271387/how-to-restart-wifi-connection

http://www.hypexr.org/linux_scp_help.php

http://www.computerhope.com/issues/ch001246.htm

https://community.onion.io/topic/1086/default-wifi-password/5

https://github.com/8devices/carambola2/issues/58

https://labs.mediatek.com/en/chipset/MT7688

https://lede-project.org/docs/guide-developer/quickstart-build-images

https://github.com/Homebrew/legacy-homebrew/issues/12378

https://github.com/lede-project