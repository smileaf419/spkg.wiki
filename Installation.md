# Installing spkg

## Setting up spkg.
Once extracted or cloned, all that should be required is to add `spkg` to your PATH via symlink or appending it to your PATH.

## Setting up as a distribution
If you choose to use spkg as a distribution you will need to run a few commands a few hours of time.

First Setup a partition, format it, and mount it.
Let’s say we booted from a live CD and we only have 1 hard drive (/dev/sda)

`cfdisk /dev/sda`

A reasonable setup consists of:
* 1M BIOS boot [sda1]
* 128M /boot (This will be enough to store about 4-5 kernels) [sda2]
* 4G swap [sda3]
* Rest of the disc for your / [sda4]

`mkswap /dev/sda3`

If you choose to use ext2 for your boot:

`mkfs.ext2 /dev/sda2`

If you choose to use ext4 for your /:

`mkfs.ext4 /dev/sda4`

`mount /dev/sda4 /mnt/leaf`

### Stage 1, Bootstrapping
On my 15yr old system, Stage 1, took ~73mins without download time.

`spkg —bootstrap /mnt/leaf`

### Stage 2, Installing Temporary Tools
Once your basic environment is setup, we’ll need to install our tools to finalize our system.

First however we’ll need to chroot into our new system. The 1st stage installed a `chroot.sh` script:

`chroot /mnt/leaf/chroot.sh`

On my system this process took about 15mins.

`spkg @temptools`

### Stage 3, Installing the Basic System
Finally we need to finish installing the rest of our system

`spkg -e @basicsystem`