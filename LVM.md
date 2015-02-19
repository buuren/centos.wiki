## Basics

https://www.centos.org/docs/5/pdf/Cluster_Logical_Volume_Manager.pdf

* Layer 0: Storage Device
* Layer 1: Physical Volume
* Layer 2: Volume group
* Layer 3: Logical volume

Basic concept: create physical volumes, group volume group of physical volumes, create logical volumes of volume group.

Create volume groups for each hard drive device:
* `pvcreate /dev/sda1 /dev/sdb1`

Combine physical volumes into 1 single volume group
* `vgcreate NameOfVolumeGroup /dev/sda1 /dev/sdb1`

Create logical volumes (file systems)
* `lvcreate -n NameOfLogicalVolume  -L 1G NameOfVolumeGroup`

Create file system:
* `mkfs.ext4 /dev/NameOfVolumeGroup/NameOfLogicalVolume`

Create mount point:
* `mkdir /NameOfLogicalVolumeData`

Mount logical volume to directory
* `mount /dev/NameOfVolumeGroup/NameOfLogicalVolume /NameOfLogicalVolumeData`

Increase size of logical volume
* `lvextend -L +500M /dev/NameOfVolumeGroup/NameOfLogicalVolume`

Resize file system:
* `resize2fs /dev/NameOfVolumeGroup/NameOfLogicalVolume`

Migrate all local data to a new hard drive device

Create a new physical volume for the new hard drive device
* `pvcreate /dev/sde`

Extend existing volume group by adding new physical volume
* `vgextend NameOfVolumeGroup /dev/sde`

Move data:
*`pvmove /dev/sda1 /dev/sde`
*`pvmove /dev/sdb1 /dev/sde`

Remove unused physical volumes from volume group
* `vgreduce NameOfVolumeGroup /dev/sda1 /dev/sdb1`

## Real tasks after system installation

Commands:

| Command  | LVM  | Physical Volume | Volume Group | Logical Volume |
| --------------- |:------------:| ---------:|:-----------------------:| --------- |
| Standard        | /boot        | 200       | Boot partition          | |
| Standard        | Type: "Swap" | 2048      | Swap                    | |
| Standard        | /home        | 8192      | Partition for home dirs | |
| Standard        | /            | 81920     | Main partition          | |

### New logical volume (shrink existing volume)

* Analyze your current filesystem information, useful commands `df -kh`, `fdisk -l`, `pvdisplay`, `vgdisplay`, `lvdisplay`, `vgs`

* `vgdisplay | grep "Free  PE"` will display if you have any free physical extends left. If the result is 0 / 0 - you have to shrink existing logical volume to add some same to volume group and then create a new logical volume. 0 PE (Physical Extend) equals to 4.00 MiB (default value)

* If the result is 0 / 0, first find the volume which you can reduce. On a running system, you cant reduce the size of root (/) root partition. In this example. I will use /tmp partition to shrink. If you already have some free space to use, move here, else continue reading:

> LV Path /dev/vg_centos6/LogVol02, 4.00 GiB

* First unmount the partition. You can't unmount the partition if any process is reading any file on that partition, so check who reads on tmp: `lsof | grep /tmp`. Check you can kill those process(es) without destroying the system. Note: (root '/') cannot be unmounted unless you boot from CD/USB and resize offline.

`lsof /tmp`

> bash       2654      root  cwd       DIR      253,4     4096          2 /tmp
>
> lsof      31888      root  cwd       DIR      253,4     4096          2 /tmp
>
> grep      31889      root  cwd       DIR      253,4     4096          2 /tmp
>
> lsof      31890      root  cwd       DIR      253,4     4096          2 /tmp

* Nothing is really holding the /tmp partition, so it can be unmounted