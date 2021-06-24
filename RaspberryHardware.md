# Raspberry Pi

<img src="https://github.com/cantsin/imls-pi-stack/blob/main/images/rpi.jpg?raw=true" align="right" width="300px" style="padding: 1em;" alt="the raspberry pi 4b; CC-BY-SA 4.0 wikipedia"/>

For the pilot, we settled on the [Raspberry Pi](https://www.raspberrypi.org/) as an implementation platform. It is low-cost open hardware, and is readily available both from brick-and-mortar retailers as well as many web outlets.

For the pilot, we used the [Model 4b](https://www.raspberrypi.org/products/raspberry-pi-4-model-b/).This makes it a quad-core, 1.5GHz ARM-based Debian device with 4GB of RAM. We have also tested on a 3B+ with 1GB of RAM.

It is our belief that a low-spec model (3B/4B with 1GB or 2GB of RAM) and a 16GB microSD card or larger will more-than-adequately work as a platform for this pilot.

# WiFi

<img src="https://github.com/cantsin/imls-pi-stack/blob/main/images/pau06.png?raw=true" align="right" width="300px" style="padding: 1em;" alt="a pau-06 adapter; CC0"/>

The wifi chipset built into the Raspberry Pi is not capable of listening (generally) to ambient wifi due to BIOS limitations. For that reason, we chose to use an external wifi device. The Ralink chipset is widely supported under Linux, and low cost devices can easily be found from many retailiers. We used the PAU06 and PAU09 devices (2.4GHz and 5GHz, respectively) for testing in the pilot.

## Support for other Wifi devices

We only support the Ralink family of adapters currently, but there is no reason any other adapter (capable of switching to [WiFi monitoring mode](https://en.wikipedia.org/wiki/Monitor_mode)) could not be used. 