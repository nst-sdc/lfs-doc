# Entering Chroot + Initial Setup

After GCC Pass 2 the cross-toolchain is complete. You now mount the virtual kernel filesystems and chroot into your LFS system. From this point, every command runs inside the system you are building.

## Step 1 — Mount virtual kernel filesystems

These are not real filesystems on disk. The kernel exposes process and device information through them. Run as your normal user (with `sudo`):

```bash
sudo mount -v --bind /dev $LFS/dev
sudo mount -vt devpts devpts -o gid=5,mode=0620 $LFS/dev/pts
sudo mount -vt proc proc $LFS/proc
sudo mount -vt sysfs sysfs $LFS/sys
sudo mount -vt tmpfs tmpfs $LFS/run

if [ -h $LFS/dev/shm ]; then
    install -v -d -m 1777 $LFS$(realpath /dev/shm)
else
    sudo mount -vt tmpfs -o nosuid,nodev tmpfs $LFS/dev/shm
fi
```

## Step 2 — Enter chroot

```bash
sudo chroot "$LFS" /usr/bin/env -i \
    HOME=/root \
    TERM="$TERM" \
    PS1='(lfs chroot) \u:\w\$ ' \
    PATH=/usr/bin:/usr/sbin \
    MAKEFLAGS="-j$(nproc)" \
    TESTSUITEFLAGS="-j$(nproc)" \
    /bin/bash --login
```

Your prompt changes to `(lfs chroot) root:/# `. The host filesystem is no longer visible. Only tools built during the cross-toolchain phase are available.

## Step 3 — Create remaining directories inside chroot

```bash
mkdir -pv /{boot,home,mnt,opt,srv}
mkdir -pv /etc/{opt,sysconfig}
mkdir -pv /lib/firmware
mkdir -pv /media/{floppy,cdrom}
mkdir -pv /usr/{,local/}{include,src}
mkdir -pv /usr/lib/locale
mkdir -pv /usr/local/{bin,lib,sbin}
mkdir -pv /usr/{,local/}share/{color,dict,doc,info,locale,man}
mkdir -pv /usr/{,local/}share/{misc,terminfo,zoneinfo}
mkdir -pv /var/{cache,local,log,mail,opt,spool}
mkdir -pv /var/lib/{color,misc,locate}
ln -sfv /run /var/run
ln -sfv /run/lock /var/lock
install -dv -m 0750 /root
install -dv -m 1777 /tmp /var/tmp
```

## Step 4 — Create essential system files inside chroot

```bash
ln -sv /proc/self/mounts /etc/mtab

cat > /etc/hosts << EOF
127.0.0.1  localhost $(hostname)
::1        localhost
EOF
```

Create `/etc/passwd`:

```bash
cat > /etc/passwd << "EOF"
root:x:0:0:root:/root:/bin/bash
bin:x:1:1:bin:/dev/null:/usr/bin/false
daemon:x:6:6:Daemon User:/dev/null:/usr/bin/false
messagebus:x:18:18:D-Bus Message Daemon User:/run/dbus:/usr/bin/false
systemd-journal-gateway:x:73:73:systemd Journal Gateway:/:/usr/bin/false
systemd-network:x:74:74:systemd Network Management:/:/usr/bin/false
systemd-resolve:x:75:75:systemd Resolver:/:/usr/bin/false
systemd-timesync:x:76:76:systemd Time Synchronization:/:/usr/bin/false
systemd-coredump:x:77:77:systemd Core Dumper:/:/usr/bin/false
nobody:x:65534:65534:Unprivileged User:/dev/null:/usr/bin/false
EOF
```

Create `/etc/group`:

```bash
cat > /etc/group << "EOF"
root:x:0:
bin:x:1:daemon
sys:x:2:
kmem:x:3:
tape:x:4:
tty:x:5:
daemon:x:6:
floppy:x:7:
disk:x:8:
lp:x:9:
dialout:x:10:
audio:x:11:
video:x:12:
utmp:x:13:
usb:x:14:
cdrom:x:15:
adm:x:16:
messagebus:x:18:
systemd-journal:x:23:
input:x:24:
mail:x:34:
kvm:x:61:
systemd-journal-gateway:x:73:
systemd-network:x:74:
systemd-resolve:x:75:
systemd-timesync:x:76:
systemd-coredump:x:77:
nogroup:x:65534:
EOF
```

## Re-entering chroot after a reboot

If you exit chroot or reboot the host, remount the virtual filesystems and re-enter:

```bash
# From the Debian host, as your normal user:
sudo mount -v --bind /dev $LFS/dev
sudo mount -vt devpts devpts -o gid=5,mode=0620 $LFS/dev/pts
sudo mount -vt proc proc $LFS/proc
sudo mount -vt sysfs sysfs $LFS/sys
sudo mount -vt tmpfs tmpfs $LFS/run

sudo chroot "$LFS" /usr/bin/env -i HOME=/root TERM="$TERM" \
    PS1='(lfs chroot) \u:\w\$ ' PATH=/usr/bin:/usr/sbin \
    MAKEFLAGS="-j$(nproc)" /bin/bash --login
```

## Checkpoint

| | Verify before moving on |
|---|---|
| ✓ | Chroot command succeeds and prompt changes to `(lfs chroot)` |
| ✓ | Inside chroot: `ls /proc` shows the virtual filesystem is mounted |
| ✓ | Inside chroot: `cat /etc/passwd` shows the root entry |
| ✓ | Inside chroot: `gcc --version` prints GCC 15.2.0 |
| ✓ | Inside chroot: `gcc -v 2>&1 \| grep Target` prints `aarch64-pc-linux-gnu` |
