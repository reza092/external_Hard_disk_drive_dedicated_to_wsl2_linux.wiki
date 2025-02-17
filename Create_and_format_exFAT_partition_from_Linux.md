# Frist start here
* https://github.com/reza092/external_Hard_disk_drive_dedicated_to_wsl2_linux/wiki

# lsblk command to find out which drive your usb stick
>lsblk

# log
NAME   MAJ:MIN RM   SIZE RO TYPE MOUNTPOINTS
sda      8:0    0 388.4M  1 disk
sdb      8:16   0    10G  0 disk [SWAP]
sdc      8:32   0  18.2T  0 disk
└─sdc1   8:33   0  18.2T  0 part
sdd      8:48   0     1T  0 disk /mnt/wslg/distro

# install parted, if not
>sudo apt-get install parted

# start parted and tell it which drive you want to perform operations on:
>sudo parted /dev/sdc

# In parted interactive mode type: (this will wipe all the data in disk and delete partitions)
>mklabel msdos

# Now reboot. And after the reboot do:
>lsblk
# log
NAME
    MAJ:MIN RM   SIZE RO TYPE MOUNTPOINTS
sda   8:0    0 388.4M  1 disk
sdb   8:16   0    10G  0 disk [SWAP]
sdc   8:32   0  18.2T  0 disk
sdd   8:48   0     1T  0 disk /mnt/wslg/distro

>sudo parted /dev/sdc

# And in parted interactive mode type:
>mkpart primary ext4 0% 100%
# log (drive is above 2TB, issue)
Error: partition length of 39063582720 sectors exceeds the msdos-partition-table-imposed maximum of 4294967295
# drive needs to convert msdos to gpt partition table (will wipe out data)
>parted /dev/sdc mklabel gpt
# log
Warning: The existing disk label on /dev/sdc will be destroyed and all data on this disk will be lost. Do you want to
continue?
Yes/No? Yes
>mkpart primary ext4 0% 100%
When the partition is created, press q to exit parted.

# but fsck finds the file system exfat! (problem, I want the disk to be .ext4 only for linux use)
>fsck -N /dev/sdc1
fsck from util-linux 2.39.3
[/usr/sbin/fsck.exfat (1) -- /dev/sdc1] fsck.exfat /dev/sdc13
* first unmounting the partition

>sudo umount /dev/sdc1
* umount: /dev/sdc1: not mounted.
# format the partition for ext4 (it cannot be formatted while mounted/in use):
>sudo mkfs.ext4 /dev/sdc1
# log output
mke2fs 1.47.0 (5-Feb-2023)
/dev/sdc1 contains a exfat file system labelled 'Elements'
Proceed anyway? (y,N) y
Creating filesystem with 4882947584 4k blocks and 305184768 inodes
Filesystem UUID: 4baf23bd-d948-4392-ad9b-257ccd5bbe6d
Superblock backups stored on blocks:
        32768, 98304, 163840, 229376, 294912, 819200, 884736, 1605632, 2654208,
        4096000, 7962624, 11239424, 20480000, 23887872, 71663616, 78675968,
        102400000, 214990848, 512000000, 550731776, 644972544, 1934917632,
        2560000000, 3855122432

Allocating group tables: done
Writing inode tables: done
Creating journal (262144 blocks): done
Writing superblocks and filesystem accounting information: done

# check with fsck
>fsck -N /dev/sdc1
fsck from util-linux 2.39.3
[/usr/sbin/fsck.ext4 (1) -- /dev/sdc1] fsck.ext4 /dev/sdc1



