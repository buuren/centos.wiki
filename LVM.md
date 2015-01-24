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