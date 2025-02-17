## How to make the external_Hard_disk_drive_dedicated_to_wsl2_linux wiki!
# in windows powershell 
>GET-CimInstance -query "SELECT * from Win32_DiskDrive"
# log : this will give something like this

DeviceID           Caption                                 Partitions Size           Model
--------           -------                                 ---------- ----           -----
\\.\PHYSICALDRIVE3 SDXC Card                               1          128577576960   SDXC Card
\\.\PHYSICALDRIVE2 WD Elements 25A3 USB Device             1          20000549721600 WD Elements 25A3 USB Device
\\.\PHYSICALDRIVE0 INTEL SSDPEKNW512G8                     3          512105932800   INTEL SSDPEKNW512G8
\\.\PHYSICALDRIVE1 LaCie Rugged Mini USB3 SCSI Disk Device 1          500105249280   LaCie Rugged Mini USB3 SCSI Disk …

# make the target disk dedicated to windows (previously formatted in .ext4 file system)
>wsl --mount \\.\PHYSICALDRIVE2 --bare
# this will make the physical drive 2 available in wsl linux system available to mount
# mount the disk in a directory (/e)
>sudo mkdir /mnt/e
>sudo lsblk
# log (after all the rams)
NAME   MAJ:MIN RM   SIZE RO TYPE MOUNTPOINTS
sda      8:0    0 388.4M  1 disk
sdb      8:16   0    10G  0 disk [SWAP]
sdc      8:32   0  18.2T  0 disk
└─sdc1   8:33   0  18.2T  0 part
sdd      8:48   0     1T  0 disk /mnt/wslg/distro

# target disk is /dev/sdc
# identify the filesystem type in wsl
>blkid
# log
/dev/sdd: UUID="10ef8fbb-8935-43a9-af26-39c86d9cf55c" BLOCK_SIZE="4096" TYPE="ext4"
/dev/sdb: UUID="b4519546-9180-4e36-8487-c14139a97d3f" TYPE="swap"
/dev/sdc1: LABEL="Elements" UUID="F8FA-9827" BLOCK_SIZE="512" TYPE="exfat" PARTLABEL="Elements" PARTUUID="0e89b029-af10-45df-bc57-efc680d43513"
/dev/sda: BLOCK_SIZE="4096" TYPE="ext4"

# mount the selected entire disk (/dev/sdc here) or partitions in windows powershell
>wls --mount \\.\PHYSICALDRIVE2 --type exfat
# for a partition
> wls --mount \\.\PHYSICALDRIVE2 --partition 



# now you need to install exfat file system handler
>sudo apt install exfat-fuse
# install exfat-utils replacement with an updated package name
>sudo apt install exfatprogs

# target disk is /dev/sdc1
> sudo mount -t exfat /dev/sdc1 /mnt/e

