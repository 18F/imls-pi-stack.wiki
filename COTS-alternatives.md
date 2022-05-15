We have, in previous phases of the work, imagined sensor management [by hook or by crook](https://grammarist.com/phrase/by-hook-or-by-crook/). This was, in part, because of necessity: we were working under time constraints, and had no infrastructure on which to maintain a long-lived sensor deployment.

As we move into our scaling phase, we have access to infrastructure. Committing to tooling -- whether homegrown or COTS -- is a commitment. 

That said, if we consider this next phase the final stepping stone on the scaling journey, where we go from 20 devices to several hundred, this is still an opportunity to *fail forward*. That is, we can either generate new infrastructure for provisioning and maintaining devices, or we can use existing COTS tooling, and *see how it goes*.

## Assumptions
https://fleetdm.com/docs/using-fleet/security-best-practices
We are working from a small set of requirements:

1. We MUST use open solutions.
2. Licensing costs MUST be zero. 
3. Software SHOULD run on a Linux stack.

## COTS Options

There are a few options. 

### ThingsBoard

[thingsboard.io](https://thingsboard.io/) CE is an open system for provisioning, managing, collecting data from, and visualizing IoT sensor platforms. It would appear that we could set up [automatic provisioning](https://thingsboard.io/docs/user-guide/device-provisioning/) (meaning that we have a base image, and when we install that on a RPi, it will on first boot talk to the TB server and provision API keys and other secrets/information.) 

There is a lot to learn here. This would arguably eliminate [directus.io](https://directus.io) as our data collection backend, as it would become redundant. ThingsBoard is not only a provisioning/management platform, but also a data collection and visualization platform. 

### openBalena

[openBalena](https://www.balena.io/docs/learn/welcome/introduction/) is a container-based framework for provisioning and managing a fleet of IoT devices. It is strictly about provisioning and management (unlike ThingsBoard). 

By container-based, I mean that it provisions devices as "brainless" devices that know how to connect to the control node. Once connected, it is possible to push containerized services to those edge devices, update services, set per-device (or whole-fleet) configuration values, and so on. 

In this regard, we would develop a base image, and push our sensing code as a container. Customization (eg. FCFS Id) would be set as a per-device config value in the openBalena dashboard (not in the containers), and we would have centralized log capture/monitoring as well as centralized configuration.

I'm unclear at the moment where [open-balena-admin](https://github.com/dcaputo-harmoni/open-balena-admin) comes into play if you're running openBalena. Does it do things via WWW that would otherwise be command-line operations? 

I'm also unclear how to build a custom openBalena base image; we would likely need to do this in order to have device tree overlay for monitor mode.

We would continue to run Directus for data capture and visualization. In this regard, we have separation of concerns.

## Compare and contrast

I have not used ThingsBoard, but I have tried openBalena. with oB, I was able to set up a base image, push  a container to the device, and interact with it. 

:shrug:

The benefit to going COTS here is that we are not reinventing the wheel. Our home-grown solution for device provisioning involves creating a setup process for imaging devices. We can set devices to auto-update, but we cannot configure or interact with a device once deployed. We have no clear logging strategy, making debugging devices at the edge difficult. In short, our solution is a "fire and forget" solution, where as something like openBalena provides C&C (command and control) over the IoT fleet.

## 20220515 MCJ

I set up an openBalena env. I created a VM on DreamCompute (a whitelabeled OpenShift, I think). Grabbed an IP addr, and pointed a domain name I had going spare at it.

I created a "fleet" (`balena fleet create`, I think). With the open edition, there can only be one organization, with as many fleets as we like. In a perfect world, I think we'd have a separate org (with separate users, potentially) for each state. However, if we stay in the open/CE world, we'll have one user that we share credentials for, and have one fleet per state.

I configured an RPi. I did this by downloading the base image, and running `balena os configure` on the image.

I flashed the configured image to my RPi.

I plugged it in (after finding a switch, and some ethernet cables, and...). It showed up with a `balena device` listing.

```
jadudm@prickle:~/path$ balena devices -f maine -j 
[
    {
        "id": 1,
        "uuid": "d5285df8ac2f222a678d1f8381591e3f",
        "device_name": "black-sea",
        "device_type": "raspberrypi4-64",
        "fleet": "admin/maine",
        "status": "Idle",
        "is_online": true,
        "supervisor_version": "12.11.38",
        "os_version": "balenaOS 2.98.11",
        "dashboard_url": "https://somedomain.io/devices/d5285df8ac2f222a678d1f8381591e3f/summary"
    }
]
jadudm@prickle:~/path$ balena devices
ID UUID    DEVICE NAME DEVICE TYPE     FLEET       STATUS IS ONLINE SUPERVISOR VERSION OS VERSION       DASHBOARD URL
1  d5285df black-sea   raspberrypi4-64 admin/maine Idle   true      12.11.38           balenaOS 2.98.11 https://somedomain.io/devices/d5285df8ac2f222a678d1f8381591e3f/summary

jadudm@prickle:~/path$ balena device d52
== BLACK SEA
ID:                    1
DEVICE TYPE:           raspberrypi4-64
STATUS:                idle
IS ONLINE:             true
IP ADDRESS:            192.168.1.165
MAC ADDRESS:           AB:A6:32:D3:81:21 6B:98:CD:F2:ED:4C
FLEET:                 admin/maine
LAST SEEN:             2022-05-15T18:43:03.632Z
UUID:                  d5285df8ac2f222a678d1f8381591e3f
COMMIT:                N/a
SUPERVISOR VERSION:    12.11.38
IS WEB ACCESSIBLE:     false
OS VERSION:            balenaOS 2.98.11
DASHBOARD URL:         https://somedomain.io/devices/d5285df8ac2f222a678d1f8381591e3f/summary
CPU USAGE PERCENT:     77
CPU TEMP C:            44
CPU ID:                1000000089ccf88b
MEMORY USAGE MB:       230
MEMORY TOTAL MB:       7862
MEMORY USAGE PERCENT:  3
STORAGE BLOCK DEVICE:  /dev/mmcblk0p6
STORAGE USAGE MB:      75
STORAGE TOTAL MB:      29007
STORAGE USAGE PERCENT: 0
```

Here's my downside considerations...

1. We're going to hopefully have a way to do a network overlay. This means we'll have to do a custom Yocto build of the balena image. There's instructions on their site, but... it will be a thing.
2. I don't know if you can set custom parameters for the container launches. Put another way, can I set network or USB passthrough to the Docker containers on the edge devices using balena? If not... :/ 
3. Base OS update is not... supported/available yet in balena/openbalena.
4. openBalena is considered beta software. 

The alternative is we either go as-was with our deployments to the RPi (acknowledging that we'll automate the imaging process, and eliminate the post-install config), in which case we're in a fire-and-forget universe. Balena, in theory, lets us poke through to the devices once in production.

Hm.

There seems to be a way to update the OS?

```
jadudm@prickle:/tmp$ balena device os-update d52
There are no available Host OS update targets for this device
```

SSH is broken because my SSL keys are broken on the server, I think. openBalena does *not* play nice with LetsEncrypt at the moment. This is bad, meaning we're in a self-signed universe. (Granted... it's unclear how many people will touch the C&C server... but I don't like it.)

## fleetdm

Fleet is an open set of tools for querying the os state of remote devices securely.

https://fleetdm.com/

If we go with our "vanilla" or "homegrown" approach, should we consider baking Fleet into our mix? We need *something* to monitor the devices, I think?

I was looking for IOT fleet monitoring tools, and found this.


 