# System Configuration Files

Write all configuration files the system reads at boot. Every file in this section is critical — a typo in `/etc/fstab` or a wrong UUID in `grub.cfg` will cause a boot failure.

All commands run **inside the chroot** as root.

---

## /etc/hostname

```bash
echo "lfs" > /etc/hostname
```

---

## /etc/hosts

```bash
cat > /etc/hosts << EOF
127.0.0.1  localhost
127.0.1.1  lfs
::1        localhost ip6-localhost ip6-loopback lfs
ff02::1    ip6-allnodes
ff02::2    ip6-allrouters
EOF
```

---

## /etc/resolv.conf

```bash
cat > /etc/resolv.conf << EOF
nameserver 8.8.8.8
nameserver 8.8.4.4
EOF
```

---

## /etc/locale.conf

```bash
cat > /etc/locale.conf << EOF
LANG=en_US.UTF-8
EOF
```

Change `en_US.UTF-8` to your preferred locale if needed.

---

## /etc/shells

```bash
cat > /etc/shells << EOF
/bin/sh
/bin/bash
/usr/bin/bash
EOF
```

---

## /etc/inputrc — Readline configuration

```bash
cat > /etc/inputrc << EOF
set horizontal-scroll-mode Off
set meta-flag On
set input-meta On
set convert-meta Off
set output-meta On
set bell-style none
"\eOd": backward-word
"\eOc": forward-word
"\e[1;5D": backward-word
"\e[1;5C": forward-word
"\e[H": beginning-of-line
"\e[F": end-of-line
"\e[5~": beginning-of-history
"\e[6~": end-of-history
"\e[3~": delete-char
EOF
```

---

## /etc/profile — System-wide shell environment

```bash
cat > /etc/profile << EOF
for i in /etc/profile.d/*.sh ; do
    if [ -r "$i" ]; then . "$i" ; fi
done
unset i
EOF
mkdir -pv /etc/profile.d
```

---

## /etc/vconsole.conf — Console keymap

```bash
cat > /etc/vconsole.conf << EOF
KEYMAP=us
EOF
```

---

## /etc/adjtime — Hardware clock

```bash
cat > /etc/adjtime << EOF
0.0 0 0.0
0
LOCAL
EOF
```

---

## Timezone

```bash
# Set to your timezone — adjust as needed
ln -sf /usr/share/zoneinfo/Asia/Kolkata /etc/localtime

# Or for UTC:
# ln -sf /usr/share/zoneinfo/UTC /etc/localtime
```

---

## Locale generation

```bash
localedef -i en_US -f UTF-8 en_US.UTF-8
```

---

## /etc/fstab

Find the UUID of your LFS root partition (exit chroot temporarily if needed, or use `blkid` inside chroot):

```bash
blkid /dev/sdb1
```

Write `/etc/fstab` using the UUID:

```bash
cat > /etc/fstab << EOF
# <file system>   <mount pt>  <type>   <options>           <dump>  <pass>
UUID=<your-uuid>  /           ext4     defaults            1       1
proc              /proc       proc     nosuid,noexec,nodev 0       0
sysfs             /sys        sysfs    nosuid,noexec,nodev 0       0
devpts            /dev/pts    devpts   gid=5,mode=620      0       0
tmpfs             /run        tmpfs    defaults            0       0
devtmpfs          /dev        devtmpfs mode=0755,nosuid    0       0
tmpfs             /tmp        tmpfs    nosuid,nodev        0       0
EOF
```

> ⚠️ Replace `<your-uuid>` with the actual UUID from `blkid`. A wrong UUID in `/etc/fstab` is one of the most common reasons the system drops to an emergency shell on first boot.

---

## Checkpoint

| | Verify before moving on |
|---|---|
| ✓ | `cat /etc/hostname` prints `lfs` |
| ✓ | `cat /etc/hosts` contains `127.0.0.1 localhost` |
| ✓ | `cat /etc/shells` lists `/bin/bash` |
| ✓ | `cat /etc/locale.conf` contains `LANG=en_US.UTF-8` |
| ✓ | `cat /etc/fstab` contains your root partition UUID (not the placeholder) |
| ✓ | `ls -la /etc/localtime` is a symlink to a valid timezone file |
