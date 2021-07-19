# Software Installation

The software that drives the wifi monitoring is not only free and open, it is in the *public domain* in the United States.

## Visit this page

You were probably reading this page on a phone, tablet, or laptop. Now, we recommend you open *this page* on the Raspberry Pi itself.

You probably already have a web browser open from the previous step. In the URL bar, type in the URL for this repository:

https://github.com/cantsin/imls-pi-stack

Then, click on `Wiki` at the top of the page, and find your way *right back here*.
## Open a Terminal

Once you're back on this page, open up a terminal. There's a little black window icon in the upper-left of the Raspberry Pi. 

[[/images/pi-command-prompt.png|location of pi command prompt]]

## Install the software

### Bootstrapping

First, copy the complete line of code below:

    bash <(curl -s -L https://raw.githubusercontent.com/cantsin/imls-pi-stack/imls-ppa/main/imls-ppa.shim)

Then, in the terminal, right-click and select **Paste**. (Or, click the **Edit** menu and select **Paste**.)

After you paste that line into the terminal, hit Return/Enter. 

## Enter your FCFS Seq Id

You'll want to look up the [FCFS Seq Id for your library outlet](https://www.imls.gov/search-compare/). For example, Berea, KY is KY0069-003. Every physical library outlet should have its own FCFS Seq Id. You'll want to get this right so that your State Data Coordinator loves you at the end of the year when you submit your data.

## Enter a device tag

This is really just a note to yourself. This might be `behind-ref-desk`, or `upstairs`, or (if you have more than one sensor in a library), you might use tags like `sensor1`, `sensor2`, and so on. 

The tag may become part of a larger dataset. When you combine your FCFS Seq Id and device tag, it will allow you to uniquely identify each of your devices in larger, combined datasets.

## Enter an API key (optional)

If you have a key for [api.data.gov](https://api.data.gov) then you may enter it now. Press "y" or "yes" to continue. If not, type in "n" or "no" to finish configuration. 

If you do have a key, please convert it to word pairs for input. To do this, follow [step 7](https://federalist-126760f7-e6ff-4146-9b00-e8966a80d7f0.app.cloud.gov/site/cantsin/10x-shared-components-phase-3/install/#step-7-enter-your-apidatagov-key) on the v1 documentation site. (Please ignore the other steps, and return here for further v2 documentation). 

### What if I make a mistake?

If you make a mistake, hold down `CTRL` (the "control" key) and press `c` several times. This will cancel the setup.

Then, press the up arrow once. This will take you back to the `bash <(curl ...)` command. Press enter to start the process over.

No worries!

## Wait

After entering your FCFS Seq Id and device tag (and optionally the API word pairs), you'll just have to wait. This is another good "have a sip of coffee" moment. 

Behind the scenes, we're installing the Raspberry Pi software.

## And you're done!

Go ahead and power the Pi off, unplug everything, and put throw everything in the box the kit came in. You can now tuck it under your arm and take it to the library for physical installation.

## Position the sensor

With your RPi in hand, you are now ready to [position the sensor somewhere in the library](./PositionTheSensor)

<!-- 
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
-->