# Summary

* We recommend a [Raspberry Pi kit of some sort](https://www.amazon.com/dp/B07BCC8PK7/). The kit should include a Raspberry Pi, case, power adapter, microSD card, and video cable. This will cost $60-100, depending on the model you choose.
* You need a wifi adapter supported by the sensor software. It must be selected from the [list below](#supported-wifi-adapter-list).

If you already have a Pi and other bits n' bobs, you do *not* need to buy a kit. The wifi adapter **must** be one that the sensor supports.
# Raspberry Pi

<img src="https://github.com/cantsin/imls-pi-stack/blob/main/images/rpi.jpg?raw=true" align="right" width="300px" style="padding: 1em;" alt="the raspberry pi 4b; CC-BY-SA 4.0 wikipedia"/>

For the pilot, we settled on the [Raspberry Pi](https://www.raspberrypi.org/) as an implementation platform. It is a low-cost, mini computer, and is readily available both from brick-and-mortar retailers as well as many web outlets.

For the pilot, we used the [Model 4b](https://www.raspberrypi.org/products/raspberry-pi-4-model-b/): a quad-core, 1.5GHz ARM-based Debian device with 4GB of RAM. We have also tested on a 3B+ with 1GB of RAM.

It is our belief that a low-spec model (3B/4B with 1GB or 2GB of RAM) and a 16GB microSD card or larger will work just fine as a platform for a wifi sensor.

# WiFi

<img src="https://github.com/cantsin/imls-pi-stack/blob/main/images/pau06.png?raw=true" align="right" width="300px" style="padding: 1em;" alt="a pau-06 adapter; CC0"/>

The wifi chipset built into the Raspberry Pi is not capable of serving as a wifi sensor due to software limitations. For that reason, we chose to use an external wifi device. The Ralink chipset is widely supported under Linux, and low cost devices can easily be found from many retailers. We used the PAU06 and PAU09 devices (2.4GHz and 5GHz, respectively) for testing in the pilot.

## Support for other Wifi devices

We only support the Ralink family of adapters currently, but there is no reason any other adapter (capable of switching to [WiFi monitoring mode](https://en.wikipedia.org/wiki/Monitor_mode)) could not be used. 

If you have another adapter, you can [file an issue on the project](https://github.com/cantsin/imls-pi-stack/issues) to ask if it is possible to add support. It will probably be faster and easier for you to purchase a known, supported device.

### Supported wifi adapter list

Devices supported by the sensor software:

* [PAU06](https://www.amazon.com/Panda-Wireless-PAU06-300Mbps-Adapter/dp/B00JDVRCI0/)
* [PAU09](https://www.amazon.com/Panda-Wireless-PAU09-Adapter-Antennas/dp/B01LY35HGO/)

*List last updated 20210625*