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
# this will make the physical drive 2 available in wsl linux system, format in .ext4 file system and mount
# Then follow the steps here and comeback to complete the next steps
https://github.com/reza092/external_Hard_disk_drive_dedicated_to_wsl2_linux/wiki/Create_and_format_exFAT_partition_from_Linux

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
>fsck -N /dev/sdc1
# log 
fsck from util-linux 2.39.3
[/usr/sbin/fsck.ext4 (1) -- /dev/sdc1] fsck.ext4 /dev/sdc1

# target disk is /dev/sdc1
> sudo mount -t ext4 /dev/sdc1 /mnt/e

# give write permission, g(group)=u(user owner) -R for recursive
>ssudo chmod -R g=u /mnt/e/
