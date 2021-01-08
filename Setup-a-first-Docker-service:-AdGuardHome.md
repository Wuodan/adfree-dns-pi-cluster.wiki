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

List the services and the tasks of the adguardhome service with:
```
docker service ls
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