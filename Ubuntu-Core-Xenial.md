http://cdimage.ubuntu.com/ubuntu-core/releases/16.04/beta-2/

fdisk /dev/sda
mkfs.ext4 /dev/sda1

mount /dev/sda1 rootfs
cd rootfs
tar ...

mount dev
mount proc
mount sysfs

echo nameserver

chroot .

apt-get update
apt-get install linux-image-4.4.0-16-generic

adduser xenial
addgroup xenial adm
addgroup xenial sudo

exit
umount

