# Wifi Session Tracking for Libraries

This software helps libraries ethically and anonymously estimate how many people use their wifi. 

It was developed by James Tranovich and Matt Jadud, federal software engineers with [18F](https://18f.gsa.gov/), with funding support from [10x](https://10x.gsa.gov/) and in collaboration with the [Institute of Museum and Library Services](https://imls.gov/). 

This software is in the **public domain**. No promises are made regarding its functionality or fitness. See the [LICENSE](https://raw.githubusercontent.com/cantsin/imls-pi-stack/main/LICENSE.md) for more information.

## Overview

If you are a library who would like to build and deploy a wifi estimation sensor, we recommend you work your way through the docs. We'll help you buy a sensor, set it up, install the code that does the monitoring, and extract your data for your own reporting as well as state/federal `WIFISESS` PLS reporting.

## Purchasing

We have some [recommendations](./RaspberryHardware) regarding the hardware you can buy to build a wifi sensor.

## Assembly

Once you have a Raspberry Pi in your possession, you will probably need to assemble it before using it. The specifics depend on the kit, so we will not cover that here. Most likely, you will also need to purchase a separate wifi antenna.

## Software installation

Once you have built the Pi, you'll need to [image a microSD card](./SoftwareInstallation#installing-the-os) with the Raspberry Pi OS.

At this point, you should be able to plug your Pi into a monitor, keyboard, and mouse, and actually turn it on!

After you get your Pi turned on, you can install the [software](./SoftwareInstallation) that runs the sensor.