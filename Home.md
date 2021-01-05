# adfree-dns-pi-cluster
Setting up a multi-service Docker application on a cluster of Raspberry Pis with shared persistent storage

There are many articles about Docker on RaspberryPi. I will document my setup here.

## Setup

### Hardware
- 3 * Raspberry Pi Zero W (plus a microSD card and power supply for each)
- A computer running Linux
- Admin access to your router

The [Raspberry Pi Zero W](https://www.raspberrypi.org/products/raspberry-pi-zero-w/) is cheap and has wireless LAN so we can avoid the hassle with cables.

Linux is required to to [flash](https://github.com/hypriot/flash) the [HypriotOS](https://blog.hypriot.com/) image to the SD card so WiFi connects on first boot.

### Shared persistent storage
A simple shared file system with [GusterFS](https://en.wikipedia.org/wiki/Gluster#GlusterFS) allows applications to store data no matter on which node containers are running.

I consider storage to belong outside of the Docker swarm and install it on the RPIs directly. Gluster would also need a container to run in privileged mode, which is not possible without workarounds.

### Multi-service Docker application
The final application consists of:
- [AdGuard Home](https://adguard.com/en/adguard-home/overview.html): DNS server that re-routes tracking domains to a "black hole"
- [pixelserv-tls](https://kazoo.ga/pixelserv-tls/): Tiny webserver for adblock that responds to all requests with nothing to speed up browsing
- [Traefik](https://traefik.io/traefik/): Proxy server so AdGuardHome and pixelserv-tls can both use ports 80 and 443

## Install operating system HypriotOS

### HypriotOS
[HypriotOS](https://blog.hypriot.com/) is based on the official [Raspberry Pi OS](https://en.wikipedia.org/wiki/Raspberry_Pi_OS) (formerly Raspbian). It is smaller than Raspbian and is ready to use Docker swarm. I had problems with Raspbian and docker-compose in the past but not with HypriotOS so far.

**On your Linux computer:**

Download the latest [Hypriot image](https://blog.hypriot.com/downloads/) for Raspberry Pi.

### flash: Script to burn HypriotOS to SD card
The Raspberry Pi Zero W have only WLan, so we need to set that up before the first boot. For this we use flash and a config file (see bottom of https://blog.hypriot.com/faq/).

_**Note:** In Raspbian we could place a wpa_supplicant.conf file on the SD card (see [Setting up a Raspberry Pi headless](https://www.raspberrypi.org/documentation/configuration/wireless/headless.md), but I don't know if this would work with HypriotOS._

**On your Linux computer:**

`
curl -LO https://github.com/hypriot/flash/releases/latest/download/flash
chmod +x flash
`
In the same folder create a file wifi.yaml with this content:




