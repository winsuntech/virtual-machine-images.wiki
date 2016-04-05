# Version

At the time of writing, Ubuntu just released the beta2 (final beta) version of Ubuntu 16.04 (Xenial Xerus). After the final release, this document will be updated accordingly.

# Download 

You need a Ubuntu 16.04 Beta2, Desktop, amd64 iso image, which is available at:

http://releases.ubuntu.com/16.04/

Also you need the Ubuntu core 16.04 beta2 tarball, which can be downloaded in:

http://cdimage.ubuntu.com/ubuntu-core/releases/16.04/beta-2/

Select `ubuntu-core-16.04-beta2-core-amd64.tar.gz`

# How it works

We use Ubuntu Desktop iso to boot the virtual machine, but not install it. The rootfs (Ubuntu core tarball) will be directly extracted to (virtual) hard drive. 

After partitioning and formatting the virtual hard drive, the DNS must be set for the chrooted environment.

Then we chroot into the ubuntu core system and install the kernel package, which will automatically install the kernel, initrd, grub configuration, as well as grub itself (bootloader on MBR).

Finally, fstab should be updated, otherwise the rootfs will be mounted as read-only in next boot. Also root password must be set, otherwise you can not login.

Here we have a minimal working system. Other things are optional, such as openssh-server, docker engine, etc. You can always install them later.

# Minimal

Boot into virtual machine with Desktop ISO image, select `try ubuntu`, and open a terminal.

```
sudo su                      # change to root
cd                           # change pwd to root home
```

Put `ubuntu-core-16.04-beta2-core-amd64.tar.gz` here. You can download it from browser or copy it from host, something like:

```
# scp ma@192.168.1.120:Downloads/ubuntu-core-16.04-beta2-core-amd64.tar.gz
# ls
ubuntu-core-16.04-beta2-core-amd64.tar.gz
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

Set hostname, hosts, network interfaces, and DNS for chrooted environment
```
echo "wisnuc"                      > etc/hostname
echo "127.0.0.1 localhost"         > etc/hosts
echo "127.0.1.1 wisnuc"            > etc/hosts
echo "[Match]"                     > /etc/systemd/network/wired.network
echo "Name=enp1s0"                >> /etc/systemd/network/wired.network
echo "[Network]"                  >> /etc/systemd/network/wired.network
echo "DHCP=ipv4"                  >> /etc/systemd/network/wired.network
echo "nameserver 208.67.222.222"   > etc/resolv.conf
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
apt-get install linux-image-4.4.0-16-generic net-tools iproute2 nano
```

During installation, `update-grub` will ask for the boot device, select `/dev/sda`.

Change root password
```
echo "root:123456" | chpasswd
```

Set fstab
```
echo "/dev/sda1 / ext4 defaults 1 1" > etc/defaults
```

Enable networkd & resolved
```
systemctl enable systemd-networkd
systemctl enable systemd-resolved
```

Exit chroot and cleanup
```
exit
umount sys proc dev
```

Now, the basic installation will work if you shutdown the VM, remove the ISO image and restart the VM.

# Go Further



