# Turn On Your Pi

You're now ready to turn on your Raspberry Pi.

You will need:

1. A USB keyboard.
2. A USB mouse.
3. A monitor with HDMI in.
4. The USB wifi dongle (the PAU06 or PAU09).

When we set up RPis, we steal the keyboard and mouse from another computer. Why? Because we're only going to need it temporarily. Once you have set up the sensor, it no longer needs a mouse, keyboard, or monitor.

For a monitor, just use one you already have. If you are unable to find a monitor with HDMI in, you could do this setup at home. Almost all TVs now have HDMI ports, and you can fiddle around in the back and plug it in to your TV. Your Raspberry Pi will be happy as a... clam?... using your TV as a display.

*Are clams happy?*

## Plug in the microSD card

In the previous step, you installed the Raspberry Pi OS onto the microSD card. Remove the card from the adapter and plug it into the bottom of the Raspberry Pi. This 1 minute video shows you how to do this.

[![insert microsd card](http://img.youtube.com/vi/xQdCoA5T8Tk/0.jpg)](http://www.youtube.com/watch?v=xQdCoA5T8Tk "insert microsd card")

## Plug in the monitor, keyboard, mouse

At about 10m into this video, you'll find a depiction of how to plug things in. We've linked you straight to that spot.

<iframe width="560" height="315" src="https://www.youtube.com/embed/" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>

[![how to assemble and connect a RPI 4](http://img.youtube.com/vi/TEuVU6id_mI/0.jpg)](http://www.youtube.com/watch?v=TEuVU6id_mI?start=606 "how to assemble and connect a RPI 4")

(Yes, this gentleman was featured earlier in this setup guide.)

## Plug in the power

This will involve a USB power adapter, a USB cable, a USB power switch (depending on the kit you purchased). You plug the cable into a USB *micro* port on the Pi. It will be labeled, and the various setup videos will guide you. 
## Turn things on

You should be able to turn things on at this point. 

The Raspberry Pi will boot up, and you will be asked several setup questions. 

1. Choose the correct country, keyboard, and timezone.
2. Set up the wifi.
3. SKIP changing the password.
4. SKIP updating the software.

We will change the password and update the software for you automatically.

If you manage to get everything set up, open up a web browser (icon in the upper left), and try visiting the IMLS homepage (https://imls.gov/) on your Raspberry Pi. If you can view that page, it means your network is working, and you're ready to continue.

If you cannot visit any web pages, you aren't going to be able to proceed. You need a working network connection on the Raspberry Pi before you proceed. If you have an ethernet cable handy, you can plug your Pi in to an ethernet port, and things should Just Work&trade;.

## Install the sensor software

After you have booted the Pi and setup the wifi, [continue on to install the sensor software](./SoftwareInstallation).



