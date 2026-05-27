# LFS User & Build Environment

Create a dedicated `lfs` user with a clean, controlled environment. Every cross-toolchain build runs as this user. This isolation prevents the host's libraries and environment variables from leaking into the LFS build.

## Step 1 — Create the `lfs` user and group

```bash
sudo groupadd lfs
sudo useradd -s /bin/bash -g lfs -m -k /dev/null lfs
sudo passwd lfs    # set a password

sudo chown -v lfs $LFS
sudo chown -v lfs $LFS/sources 2>/dev/null || true
```

## Step 2 — Write `.bash_profile`

Log in as `lfs` and create `/home/lfs/.bash_profile` with exactly this content:

```bash
exec env -i HOME=$HOME TERM=$TERM PS1='\u:\w\$ ' /bin/bash
```

`exec env -i` replaces the current shell with a completely clean environment — no host variables, no host PATH, nothing. Only `TERM` is kept so your terminal works correctly.

## Step 3 — Write `.bashrc`

Create `/home/lfs/.bashrc` with exactly this content:

```bash
set +h
umask 022
LFS=/mnt/lfs
LC_ALL=POSIX
LFS_TGT=aarch64-lfs-linux-gnu
PATH=/usr/bin
if [ ! -L /bin ]; then PATH=/bin:$PATH; fi
PATH=$LFS/tools/bin:$PATH
CONFIG_SITE=$LFS/usr/share/config.site
export LFS LC_ALL LFS_TGT PATH CONFIG_SITE
```

### Why each setting matters

| Setting | Purpose |
|---|---|
| `set +h` | Disables bash's hash table. Forces bash to search `$PATH` fresh each time so newly built tools are found before cached host tools. |
| `umask 022` | New files get `644`, directories get `755`. Prevents permission errors in installed packages. |
| `LC_ALL=POSIX` | Forces the C locale. Prevents locale-specific behaviour in `sort`, `grep`, `awk` that would break build scripts. |
| `LFS_TGT=aarch64-lfs-linux-gnu` | Target triple: `aarch64` = ARM 64-bit, `lfs` = vendor tag, `linux-gnu` = OS and ABI. Tells GCC and Binutils what to produce code for. |
| `PATH=$LFS/tools/bin:$PATH` | Cross-tools directory comes first — tools built during the cross-toolchain phase are found before host tools. |
| `CONFIG_SITE` | Tells autoconf to use LFS-specific site defaults. |

## Step 4 — Verify the environment

```bash
su - lfs
echo $LFS
echo $LFS_TGT
echo $PATH
```

Expected output:
```
/mnt/lfs
aarch64-lfs-linux-gnu
/mnt/lfs/tools/bin:/usr/bin
```

## Checkpoint

| | Verify before moving on |
|---|---|
| ✓ | `su - lfs` succeeds and opens a clean shell |
| ✓ | `echo $LFS` returns `/mnt/lfs` |
| ✓ | `echo $LFS_TGT` returns `aarch64-lfs-linux-gnu` |
| ✓ | `echo $PATH` starts with `/mnt/lfs/tools/bin` |
| ✓ | `echo $LC_ALL` returns `POSIX` |
| ✓ | `set \| grep -i color` returns nothing (clean environment has no colour variables) |

## Re-entering the lfs environment after a reboot

If you restart the host or log out, remount the LFS partition and switch back to the lfs user:

```bash
sudo mount -v /dev/sdb1 $LFS    # skip if using /etc/fstab auto-mount
su - lfs
```

The `$LFS` and `$LFS_TGT` variables are re-set by `.bashrc` automatically.
