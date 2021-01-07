Any application wanting to persist data needs a persistent storage. And with GlusterFS we can set up a volume - shared over the network - so all nodes have the same data.

## Setup GlusterFS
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
