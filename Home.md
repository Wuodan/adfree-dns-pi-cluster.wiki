# adfree-dns-pi-cluster
Setting up a multi-service Docker application on a cluster of Raspberry Pis with shared persistent storage

There are many articles about Docker on RaspberryPi. I will document my setup here.

## Setup

### Hardware
- 3 * Raspberry Pi Zero W (plus a microSD card and power supply for each)
- A computer running Linux
- A card reader for the microSD cards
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

### Tutorials:
1. [Install operating system HypriotOS](https://github.com/Wuodan/adfree-dns-pi-cluster/wiki/Install-operating-system-HypriotOS)
1. [Persistent storage with GlusterFS](https://github.com/Wuodan/adfree-dns-pi-cluster/wiki/Persistent-storage-with-GlusterFS)
1. [Pi initial setup](https://github.com/Wuodan/adfree-dns-pi-cluster/wiki/Pi-initial-setup)
1. [Setup a first Docker service: AdGuardHome](https://github.com/Wuodan/adfree-dns-pi-cluster/wiki/Setup-a-first-Docker-service:-AdGuardHome)






## Next steps
* Certificates for https (dehydrated to auto-refresh for DynDns)
* pixelserv-tls as Docker service
* Traefik so both AdGuardHome and pixelserv-tls can use ports 80 and 443
* Grafana for fancy metrics
* I still want that LED to do something