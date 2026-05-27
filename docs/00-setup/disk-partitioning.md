# Disk Partitioning & Mounting

You will partition the second 40 GB virtual disk (`/dev/sdb`) and mount it at `/mnt/lfs`. This disk is where your entire LFS system will be built and will eventually boot from.

> ⚠️ **Double-check before partitioning**: run `lsblk` and confirm the disk you are about to partition is the 40 GB second disk, **not** your Debian OS disk. Partitioning the wrong disk will destroy your Debian installation.

## Step 1 — Identify your second disk

```bash
lsblk
# or:
ls /dev/sd*
```

Expected output — Debian OS on `sda`, empty LFS disk on `sdb`:
```
sda    30G
sdb    40G   ← this one
```

## Step 2 — Create a GPT partition table and partition

```bash
sudo fdisk /dev/sdb
```

Inside `fdisk`:
1. Press `g` — create a new GPT partition table
2. Press `n` — create a new partition
3. Accept all defaults (partition 1, full disk)
4. Press `w` — write and exit

Verify:
```bash
lsblk /dev/sdb
# should show: sdb with one child sdb1
```

> **Why GPT?** GPT (GUID Partition Table) is the modern standard, supports disks larger than 2 TB, and is required by UEFI. ARM64 systems use UEFI, so GPT is the correct choice.

## Step 3 — Format as ext4

```bash
sudo mkfs.ext4 /dev/sdb1
```

## Step 4 — Export `$LFS` and mount

```bash
export LFS=/mnt/lfs
sudo mkdir -pv $LFS
sudo mount -v /dev/sdb1 $LFS
df -h $LFS     # verify it is mounted
```

## Step 5 — Make the mount persistent across reboots

Add to `/etc/fstab` on the **Debian host** so the partition mounts automatically:

```bash
sudo nano /etc/fstab
```

Add this line at the bottom (replace `sdb1` with your actual partition name):

```
/dev/sdb1   /mnt/lfs   ext4   defaults   1   1
```

Or use the UUID for reliability:

```bash
blkid /dev/sdb1   # copy the UUID value
```

Then in `/etc/fstab`:

```
UUID=<your-uuid>   /mnt/lfs   ext4   defaults   1   1
```

Sample `/etc/fstab` after adding the LFS line:

```
# Debian OS root
UUID=f6b6b1ec-6967-4bcc-84fe-581d66fecb76  /         ext4  defaults  0  1
/swap.img    none    swap    sw    0    0

# LFS partition
/dev/sdb1    /mnt/lfs   ext4   defaults   1   1
```

## Step 6 — Export `$LFS` persistently

If you restart the host, `$LFS` needs to be set again in every shell session. Add it to `~/.bashrc`:

```bash
echo 'export LFS=/mnt/lfs' >> ~/.bashrc
source ~/.bashrc
```

## Checkpoint

| | Verify before moving on |
|---|---|
| ✓ | `lsblk` shows `/dev/sdb1` mounted at `/mnt/lfs` |
| ✓ | `df -h $LFS` shows ~40 GB available |
| ✓ | `echo $LFS` prints `/mnt/lfs` in a new terminal session |
