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

New logical volume after system installation:

* Analyze your current filesystem information, commands `df -kh`, `fdisk -l`, `pvdisplay`, `vgdisplay`, `lvdisplay`