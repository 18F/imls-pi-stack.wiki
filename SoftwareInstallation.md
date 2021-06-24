# Software Installation

To set up a Raspberry Pi, a librarian first needs to install the [Raspberry OS](https://www.raspberrypi.org/software/) onto a microSD card, and then they need to pull the relevant packages from this repository. 

## Installing the OS

<img src="https://www.raspberrypi.org/homepage-9df4b/static/md-82e922d180736055661b2b9df176700c.png" align="right" width="300px" style="padding: 1em;" alt="the raspberry pi imager; CC0"/>

To setup the Raspberry Pi, we first ask the user to download the [Raspberry Pi Imager](https://www.raspberrypi.org/software/). This is a free and open tool for Mac, Windows, and Linux that aids in the creation of microSD cards for the Pi. 

The imaging tool allows the user to select their operating system (there are multiple options), and then install it on a microSD card plugged into their computer. It is free, open, reliable, and makes it very easy to set up the "boot disk" for the Raspberry Pi.

## Adding the packages in this repository

We have set this repository up as a Debian PPA (Personal Package Archive). A PPA allows developers to distribute newer or custom software to users via the same delivery mechanism that the Debian or Raspberry OS uses to update and upgrade its own packages. 

To add the IMLS PPA as a repository, you will need to add two GPG keys used to sign (verify the authenticity) of the packages in this repository:

    curl -s --compressed https://github.com/cantsin/imls-pi-stack/imls-ppa/KEY.gpg | sudo apt-key add -
    curl -s --compressed https://github.com/cantsin/imls-pi-stack/imls-ppa/KEY_ALT.gpg | sudo apt-key add -

You may then add the PPA and update its package list on your system:

    sudo curl -s --compressed -o /etc/apt/sources.list.d/imls-ppa.list https://github.com/cantsin/imls-pi-stack/imls-ppa/contents.list
    sudo apt update -y

And finally install the relevant package from this PPA:

    sudo apt install -y session-counter-csv

### Bootstrapping

We have also provided a bootstrap script that does all of the above steps for you:

    bash <(curl -s -L https://raw.githubusercontent.com/cantsin/imls-pi-stack/imls-ppa/main/imls-ppa.shim)

## What this repository provides

We provide three packages:

- `input-initial-configuration`
  * Reads in the FCFS Seq Id for the library where the Pi is deployed.
  * Reads in a hardware identification tag that helps the librarian know where the device is installed (eg. "reference desk").

- `session-counter`
  * The actual wifi tracking mechanism, written in `go`:
    * Listens passively to wifi chatter and records anonymously which device was seen and for how long
    * "Forgets" about absent devices if they are gone for more than 2 hours

- `session-counter-csv`
  * Lists the above two as dependencies (thus, installing this package also installs the other two packages)
  * Sets up a standalone server on the Pi
    * Allows the user to download CSVs and images (which are generated at the end of each day)

### About the bootstrap

We considered multiple paths to bootstrapping a Raspberry Pi.

1. There are custom IoT operating systems that can be used or licensed. For a pilot, this was not a path we wanted to explore. These often have specific packaging and signing requirements, and further, we were not confident that a librarian (working unsupported) could actually configure a device running one of these operating systems.

2. We considered building a custom Raspbian image that "baked in" the setup scripts. However, there was always the problem of getting user-specific data onto the device. Either a librarian had to boot the Pi and enter the requisite information, or some kind of tricky "name your parameters *this* and save it on a USB stick called *this*" would have been necessary. This is what led us to our final approach, which was...

3. Use the stock operating system image. This is the image that has the highest probability of being up-to-date, most secure, and most easily used as a "fixed point" in our configuration. It has the best support for installation (the imager "just works"), and the bootstrap script becomes a single-line copy-paste instruction to the librarian. 

If we were scaling, we could *consider* other approaches, but the questions would be come:

1. Is another approach *easier* for the user?
2. Is another approach *less error prone* for the user?
3. Is another approach *more secure* for the user?

and each of these questions (and others) would have to be held in balance with each-other. We believe our current solution is simple, reasonably secure, and able to be carried out by a wide range of users.
