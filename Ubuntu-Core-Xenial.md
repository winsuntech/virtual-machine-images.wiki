# Download 

You need a Ubuntu 16.04 Beta2, Desktop, amd64 iso image, as well as Ubuntu core 16.04 beta2, which can be downloaded in following page:

http://cdimage.ubuntu.com/ubuntu-core/releases/16.04/beta-2/

Download `ubuntu-core-16.04-beta2-core-amd64.tar.gz`

# The Basic

Boot into virtual machine with Desktop ISO image, select `try ubuntu`, and open a terminal.

```
sudo su                      # change to root
cd                           # change pwd to root home
```

Put `ubuntu-core-16.04-beta2-core-amd64.tar.gz` here. You can download it from browser or copy it from host, something like:

```
# scp ma@192.168.1.120:Downloads/ubuntu-core-16.04-beta2-core-amd64.tar.gz
# ls
`ubuntu-core-16.04-beta2-core-amd64.tar.gz`
```

Create partitions on /dev/sda and format it with ext4.

```
fdisk /dev/sda
mkfs.ext4 /dev/sda1
```

Mount the `sda1` partition
```
mkdir rootfs
mount /dev/sda1 rootfs
cd rootfs
```

Extract the rootfs
```
tar xf ../ubuntu-core-16.04-beta2-core-amd64.tar.gz
```

Set DNS for chrooted environment

```
echo "nameserver 208.67.222.222" > etc/resolv.conf
```

Set fstab
```
echo "/dev/sda1 / ext4 defaults 1 1" > etc/defaults
```

Enter chroot
```
mount -t devtmpfs none dev
mount -t proc none proc
mount -t sysfs none sys
chroot .
```

Install kernel. You can use `apt-cache search linux-image` to figure out the latest kernel available.
```
apt-get update
apt-get install linux-image-4.4.0-16-generic
```

During installation, `update-grub` will ask for the boot device, select `/dev/sda`.

Change root password
```
echo "root:123456" | chpasswd
```

Now, the basic installation will work if you shutdown the VM, remove the ISO image and restart the VM.

# Go Further



