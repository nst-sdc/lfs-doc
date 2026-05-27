# GRUB 2.14 Bootloader Setup

Install GRUB so the VM firmware can find and load your LFS kernel.

> ⚠️ **Heads up**: GRUB installation and configuration for ARM64 on VMware Fusion involves several variables specific to your setup (partition layout, UUIDs, EFI vs BIOS boot). The steps below reflect the arm64-r13.0-74 approach — verify each command against your actual disk layout before running.

---

## Step 1 — Identify your EFI setup

Check whether your VMware Fusion VM uses UEFI or BIOS boot:

```bash
ls /sys/firmware/efi    # if this exists, you have UEFI
```

For UEFI boot (most ARM64 VMs), you need an EFI System Partition (ESP). Check whether one was created on your disk:

```bash
# From the Debian host (outside chroot):
lsblk -o NAME,SIZE,FSTYPE,PARTTYPE
```

If no EFI partition exists and you need one, you will need to repartition. A common layout for UEFI + LFS:

| Partition | Size | Type | Purpose |
|---|---|---|---|
| `sdb1` | 512 MB | EFI System | EFI boot partition (FAT32) |
| `sdb2` | 39.5 GB | Linux filesystem | LFS root (ext4) |

---

## Step 2 — Install GRUB (UEFI)

Exit the chroot first, then run from the Debian host:

```bash
exit    # exit chroot

# Mount EFI partition (adjust partition name to match your layout)
sudo mkdir -p $LFS/boot/efi
sudo mount /dev/sdb1 $LFS/boot/efi    # sdb1 = EFI partition

# Install GRUB EFI binary
sudo grub-install --target=arm64-efi \
                  --efi-directory=$LFS/boot/efi \
                  --bootloader-id=LFS \
                  --removable \
                  --root-directory=$LFS
```

`--removable` forces a fallback boot path (`BOOTAA64.EFI`) which ensures the VM firmware finds GRUB without relying on NVRAM variables that may not persist between reboots.

Re-enter chroot:

```bash
sudo chroot "$LFS" /usr/bin/env -i HOME=/root TERM="$TERM" \
    PS1='(lfs chroot) \u:\w\$ ' PATH=/usr/bin:/usr/sbin \
    /bin/bash --login
```

---

## Step 3 — Install GRUB (BIOS / legacy)

If your VM uses BIOS boot (no EFI):

```bash
exit    # exit chroot

sudo grub-install /dev/sdb    # target the whole disk, not a partition

# Re-enter chroot
sudo chroot "$LFS" /usr/bin/env -i HOME=/root TERM="$TERM" \
    PS1='(lfs chroot) \u:\w\$ ' PATH=/usr/bin:/usr/sbin \
    /bin/bash --login
```

---

## Step 4 — Write grub.cfg

Get the UUID of your LFS root partition:

```bash
blkid /dev/sdb2    # adjust partition name to your root partition
```

Create `/boot/grub/grub.cfg`:

```bash
mkdir -pv /boot/grub

cat > /boot/grub/grub.cfg << "EOF"
set default=0
set timeout=5

insmod part_gpt
insmod ext2

menuentry "Linux From Scratch 13.0 (ARM64)" {
    linux /boot/vmlinuz-6.19.10-lfs root=UUID=<your-uuid> ro
}
EOF
```

> ⚠️ **Replace `<your-uuid>`** with the UUID from `blkid`. This is the most common cause of boot failure on first attempt. A wrong UUID causes the kernel to drop to an emergency shell (or panic) because it cannot find the root filesystem.

Verify the file contains the correct UUID:

```bash
cat /boot/grub/grub.cfg
```

---

## Step 5 — Add EFI partition to /etc/fstab (UEFI only)

If using UEFI, add the EFI partition to `/etc/fstab` so it mounts automatically:

```bash
# Get UUID of EFI partition
blkid /dev/sdb1

# Add to /etc/fstab:
# UUID=<efi-uuid>   /boot/efi   vfat   defaults   0   2
```

---

## Checkpoint

| | Verify before moving on |
|---|---|
| ✓ | `cat /boot/grub/grub.cfg` contains a valid `menuentry` |
| ✓ | The UUID in `grub.cfg` matches `blkid` output for your root partition |
| ✓ | GRUB binary installed: `ls /boot/efi/EFI/LFS/` (UEFI) or `ls /boot/grub/` (BIOS) contains GRUB files |
