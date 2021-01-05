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

## Install operating system HypriotOS

### HypriotOS
[HypriotOS](https://blog.hypriot.com/) is based on the official [Raspberry Pi OS](https://en.wikipedia.org/wiki/Raspberry_Pi_OS) (formerly Raspbian). It is smaller than Raspbian and is ready to use Docker swarm. I had problems with Raspbian and docker-compose in the past but not with HypriotOS so far.

**On your Linux computer:**

Download the latest [Hypriot image](https://blog.hypriot.com/downloads/) for Raspberry Pi.

### flash: Script to burn HypriotOS to SD card
The Raspberry Pi Zero W have only WLan, so we need to set that up before the first boot. For this we use flash and a config file (see bottom of https://blog.hypriot.com/faq/).

> _**Note:** In Raspbian we could place a wpa_supplicant.conf file on the SD card (see [Setting up a Raspberry Pi headless](https://www.raspberrypi.org/documentation/configuration/wireless/headless.md), but I don't know if this would work with HypriotOS._

**On your Linux computer:**

```
curl -LO https://github.com/hypriot/flash/releases/latest/download/flash
chmod +x flash
```

In the same folder create a file wifi.yaml with the content of [setup-SDcard/wifi.yaml](https://github.com/Wuodan/adfree-dns-pi-cluster/blob/main/setup-SDcard/wifi.yaml).

1. Set the value of `country` to your 2 letter country code.
1. Set the value of `ssid` to your ssid.
1. Generate an encrypted PSK on the command line with: `wpa_passphrase "your-ssid"`. You will be asked for the password.
1. Set the value of `psk` to the output of the last step without quotes (see [here](https://www.raspberrypi.org/documentation/configuration/wireless/wireless-cli.md)).
1. Set `name` to a username you like
1. Set `hostname` to `rpi0w-0` (Raspberry Pi Zero W number 0)

On the command line, run `lsblk`.

Place a microSD card into the card reader and plug it into your computer.

Run `lsblk` to find out if the SD card is visible:
```
lsblk
```

Finally flash the downloaded HypriotOS image with:

```
./flash --userdata wifi.yaml <path-to-image>
```

> _Note: If the script fails with `BLKRRPART failed: Device or resource busy`, then try [this version](https://github.com/Wuodan/flash/blob/hdparm_in_loop/flash), see this [pull-request](https://github.com/hypriot/flash/pull/192)._

## Boot a Raspberry Pi

1. Put the SD card in a Raspberry Pi and power it up. Place it close to the router for better network speed.
1. On the router check if the Pi is connecting.
1. On the router note the IP of the Pi and tell the router to always assign the same IP.
1. SSH into the Pi

If the above works, set a new hostname `rpi0w-1` in the wifi.yaml file and flash the second microSD card. Repeat for the third card with hostname `rpi0w-2`.

## Pi initial setup

### Check date/time
On each Pi, first execute `date` to check if it picked up a correct date/time from NTP.

If not, execute `sudo /etc/init.d/ntp stop && sudo ntpd -q  -g && sudo reboot`.

### Set new password
Set a new password with `passwd`.

### Disable cloud-init
Disable cloud-init or it will reset hostname and hosts-file. Execute:

```
sudo touch /etc/cloud/cloud-init.disabled
```

> _Note: Preserving hosts-file with 'manage_etc_hosts' did not work._

### Reduce power consumption
To save about 30 mW, disable HDMI and bluetooth. The LED could be disabled too. (More info [here](https://www.pidramble.com/wiki/benchmarks/power-consumption), [here](https://www.jeffgeerling.com/blogs/jeff-geerling/controlling-pwr-act-leds-raspberry-pi) and [here](https://learn.pi-supply.com/make/how-to-save-power-on-your-raspberry-pi/#switch-off-usb-lan-ic).)

```
# Turn off HDMI
sudo /opt/vc/bin/tvservice -o
# Turn off bluetooth
printf '\n# disable bluetooth\ndtoverlay=pi3-disable-bt\n' | sudo tee -a /boot/config.txt
```

> _Note: Having the onboard LED blink on the node where AdGuardHome is running would be cool._

### Edit hosts file
Add the other 2 Pis to /etc/hosts (replace ip-address and don't add the current Pi itself):
```
echo 'ip-adress rpi0w-1' | sudo tee -a /etc/hosts
echo 'ip-adress rpi0w-2' | sudo tee -a /etc/hosts
```

### Update OS and reboot
```
sudo apt update && sudo apt full-upgrade -y && sudo reboot
```

## Persistent storage with GlusterFS
Any application wanting to persist data needs a persistent storage. And with GlusterFS we can set up a volume - shared over the network - so all nodes have the same data.

### Setup GlusterFS
On each Pi, run:

```
sudo apt install glusterfs-server -y
sudo systemctl enable glusterd
sudo service glusterd start
sudo mkdir -p /mnt/gluster/{mount,volume}/docker
```

From one Pi (rpi0w-0) probe the other 2 nodes:

```
sudo gluster peer probe rpi0w-1
sudo gluster peer probe rpi0w-2
```

Check the connections with:
```
sudo gluster pool list
```
to see something like:
```
UUID                                    Hostname        State
733cb85d-11fd-4d38-acb1-1ebc73e86616    rpi0w-1         Connected 
58cde520-50d7-4d4e-ac26-53e715bfa800    rpi0w-2         Connected 
fa23c046-73b4-4e88-afe0-8758b6c3078f    localhost       Connected
```

Create and start the GlusterFS volume with:
```
sudo gluster volume create docker replica 3 \
  rpi0w-0:/mnt/gluster/volume/docker \
  rpi0w-1:/mnt/gluster/volume/docker \
  rpi0w-2:/mnt/gluster/volume/docker \
  force
sudo gluster volume start docker
```
> _Note: Without `force` gluster will refuse to create a volume on the root partitions._

Verify the GlusterFS volume with:
```
sudo gluster volume info
```

On each Pi, mount the volume and add it to `/etc/fstab`:
```
echo 'localhost:/docker /mnt/gluster/mount/docker glusterfs defaults,_netdev,backupvolfile-server=localhost 0 0' \
  | sudo tee -a /etc/fstab
sudo mount.glusterfs localhost:/docker /mnt/gluster/mount/docker
sudo chown -R root:docker /mnt/gluster/mount/docker
```

GlusterFS internally stores data in `/mnt/gluster/volume/docker`, best not edit anything in there.
But the volume is visible on `/mnt/gluster/mount/docker` so let's test it.

On one node, create a file:
```
sudo touch /mnt/gluster/mount/docker/test
```
and on another node list the file and delete it:
```
ls -l /mnt/gluster/mount/docker/test
sudo rm /mnt/gluster/mount/docker/test
```

## Setup a first Docker service: AdGuardHome
AdGuardHome is a DNS server and a DNS sinkhole for ads & tracking. It acts as DNS server in the network by:
* answering to DNS lookups
* forwarding lookups to other DNS servers
* caching

Lookups for ads & tracking sites are filtered by filter lists.

From one Pi, deploy a first service for AdGuardHome with:
```
docker service create \
  --name adguardhome \
  --replicas 1 \
  --mount type=bind,source=/mnt/gluster/mount/docker/adguardhome/work,target=/opt/adguardhome/work \
  --mount type=bind,source=/mnt/gluster/mount/docker/adguardhome/conf,target=/opt/adguardhome/conf \
  --publish 53:53/tcp --publish 53:53/udp \
  --publish 80:80/tcp --publish 3000:3000/tcp \
  --publish 443:443/tcp \
  --publish 853:853/tcp \
  wuodan/adguardhome
```

> _Note: The official Docker image `adguard/adguardhome` for ADGuardHome does not work on the Pi Zero. Thus the `wuodan/adguardhome` image is used here. See [here](https://github.com/AdguardTeam/AdGuardHome/issues/2133#issuecomment-754871034) for more info._

This creates a service named `adguardhome` with one container (`replicas`) on a random node. Data is stored in:
1. `/mnt/gluster/mount/docker/adguardhome/conf`
1. `/mnt/gluster/mount/docker/adguardhome/work`

The ports are documented [here](https://hub.docker.com/r/adguard/adguardhome). The ports to run a DHCP server are not used in this service.

List the tasks of the service with:
```
docker service ps adguardhome
```
to see:
```
ID             NAME                IMAGE                       NODE      DESIRED STATE   CURRENT STATE           ERROR     PORTS
xw46apys0cdx   adguardhome.1       wuodan/adguardhome:latest   rpi0w-0   Running         Running 2 hours ago               
```

In a browser open port `3000` of **any** Pi ([http://rpi0w-2:3000](http://rpi0w-2:3000)) to start the web-setup of AdGuardHome. After the web-setup you are redirected to port `80` and port `3000` is no longer available.

The above output shows the container running on node `rpi0w-0`. That little bugger is about to die! ssh to its console and kill it.
```
sudo reboot
```

From another Pi, repeatedly check the service until a new container is started:
```
docker service ps adguardhome
```

Open AdGuardHome in your browser ([http://rpi-1](http://rpi-1)) to check if your settings were preserved. The configuration file of AdGuardHome is in `/mnt/gluster/mount/docker/adguardhome/conf`.

### Set new DNS server on the router
In the admin console of your router, add as many IP-addresses of Pis as you can. My home router allows 2, which is enough for a simple fail-over scenario.

The web console of AdGuardHome quickly shows the DNS queries.

## Next steps
* Certificates for https (dehydrated to auto-refresh for DynDns)
* pixelserv-tls as Docker service
* Traefik so both AdGuardHome and pixelserv-tls can use ports 80 and 443
* Grafana for fancy metrics
* I still want that LED to do something