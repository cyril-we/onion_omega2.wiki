# Installing a custom LEDE OS on the Onion Omega2

## About
The Onion Omega2 comes with a pre-installed Operating System based on OpenWRT.
This wiki is for people who want to build and install their own Linux Operating System into an Omega2.

## Note
You need a Linux-based OS on your computer for the following instructions.
We chose to create an LEDE distribution for this so it can be light and boot really fast.

## Downloading LEDE
https://github.com/lede-project/source/releases
Here you can find the latest version of LEDE, download it and unzip it in your computer.

## Configuration
To create a default configuration

`make defconfig`

To create a customized configuration

`make menuconfig`

## Building the OS
`make V=s`

You can add a `-j<number>`at the end to specify the number of jobs (commands) to run simultaneously. If there is more than one -j option, the last one is effective. If the -j option is given without an argument,make will not limit the number of jobs that can run simultaneously.

## Connecting to the Omega2


## Upgrading the Operating System
`# sysupgrade openwrt-ar71xx-generic-onion-omega-squashfs-factory.bin`

wiki.onion.io

https://wiki.onion.io/Tutorials/Contents

https://wiki.onion.io/Tutorials/Using-USB-Storage

https://wiki.onion.io/Get-Started

https://wiki.onion.io/tutorials/cross-compile

docs.onion.io

https://docs.onion.io/omega2-docs/the-omega-and-wireless-connectivity.html

https://docs.onion.io/omega2-docs/first-time-setup-command-line.html

others

https://doc.ubuntu-fr.org/minicom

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