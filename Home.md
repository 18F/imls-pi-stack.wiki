# Wifi Session Tracking for Libraries

This software helps libraries ethically and anonymously estimate how many people use their wifi. 

## Overview

If you are at a library that would like to build and deploy a wifi estimation sensor, we **highly recommend** you first read the documentation. Reading through the sections on the right is what we recommend. The docs will help you buy a sensor, set it up, install the code that does the monitoring, and extract your data for your own reporting as well as state/federal `WIFISESS` PLS reporting.

We have piloted the technology and documentation with colleagues of yours, and yes, you are able to do this. 

## Upgrading from v1 to v2

If you already have an older version of our software, we recommend doing a clean re-install of the [Raspberry OS](./InstallingTheOs) and then proceeding to [software installation](./SoftwareInstallation). (And _thank you_ for piloting both versions!)

## Purchasing

We have [requirements](./RaspberryHardware) regarding the hardware for the sensor, and recommendations for what you can buy to build your own wifi sensor.

The software that drives the wifi sensors only works with a limited set of hardware.

## Assembly

Once you have a Raspberry Pi kit in your possession, you will need to [assemble it before using it](./Assembly). The specifics depend on the kit, so we will not cover that here. 

## Software installation

Once you have built the Pi, you'll need to [set up a microSD card](./InstallingTheOs) with the Raspberry Pi OS.

At this point, you should be able to plug your Pi into a monitor, keyboard, and mouse, and actually [turn it on](./TurnOnYourPi)!

After you get your Pi turned on, you can install the [software](./SoftwareInstallation) that runs the sensor.

## About

This software was developed by James Tranovich and Matt Jadud, federal software engineers with [18F](https://18f.gsa.gov/), with funding support from [10x](https://10x.gsa.gov/) and in collaboration with the [Institute of Museum and Library Services](https://imls.gov/). 

This software is in the **public domain**. No promises are made regarding its functionality or fitness. See the [LICENSE](https://github.com/cantsin/imls-pi-stack/blob/main/LICENSE.md) for more information.
