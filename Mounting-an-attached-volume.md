Attaching a volume to an openstack instance via the dashboard is easy and self-explaining.

In Linux this volume is available as a device under /dev/sdb for example.
 
First you have to create a disk partition for this device using fdisk:
`fdisk /dev/sdb`
Then you get a menu where you can add a partition and then write the partition to the disk. The name of the partition is sdb1 (partition 1 on disk b).

Second you make a filesystem on the disk using mkfs: `mkfs /dev/sdb1`

Finally you mount the filesystem into the directory tree of /: 
```
mkdir /my/own/datadir
mount -t ext4 /dev/sdb1 /my/own/datadir
```
As file system type typically ext4 is choosen.



