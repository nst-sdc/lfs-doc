# Common Pitfalls & Fixes

A collection of known failure points encountered building LFS arm64-r13.0-74 on VMware Fusion 13 with Debian 13 ARM64.

---

## Environment & Setup

### `$LFS` variable lost after reboot or shell restart

**Problem**: `export LFS=/mnt/lfs` only persists for the current shell session. Restarting the VM or opening a new terminal loses it.

**Fix**: Add it to `~/.profile` (for login shells) and `~/.bashrc`:

```bash
nano ~/.profile
# Add at the bottom:
export LFS=/mnt/lfs
export LFS_TGT=$(uname -m)-lfs-linux-gnu
export LC_ALL=POSIX
export PATH=$LFS/tools/bin:/usr/bin:/bin
set +h
umask 022
```

---

### LFS partition not mounted after reboot

**Problem**: The second disk unmounts on reboot. Installing packages without `$LFS` set goes to the host system.

**Fix**: Add a permanent entry to the **host's** `/etc/fstab`:

```bash
sudo nano /etc/fstab
# Add:
/dev/sdb1   /mnt/lfs   ext4   defaults   1   1
```

Or use the UUID (more robust if disk names change):

```bash
blkid /dev/sdb1   # get UUID
# Then in /etc/fstab:
UUID=<your-uuid>   /mnt/lfs   ext4   defaults   1   1
```

---

### `/bin/sh` points to `dash` instead of `bash`

**Problem**: Debian uses `dash` as the default `/bin/sh`. LFS build scripts use bash-specific syntax and fail with dash.

**Fix**:

```bash
sudo ln -sf bash /bin/sh
ls -la /bin/sh    # verify: /bin/sh -> bash
```

---

## Cross-Toolchain

### GCC Pass 1 — wrong prerequisite versions

**Known issue in some build notes**: The old pitfalls section in our source document incorrectly listed:
- `gcc-14.2.0` (wrong — should be `gcc-15.2.0`)
- `mpfr-4.2.1` (wrong — should be `mpfr-4.2.2`)
- `mpc-1.3.1` (wrong — should be `mpc-1.4.0`)

**Always use the correct versions from the package versions table**:

| Package | Correct version |
|---|---|
| GCC | 15.2.0 |
| MPFR | 4.2.2 |
| MPC | 1.4.0 |
| GMP | 6.3.0 |

---

### GCC Pass 1 — `limits.h` step fails

**Problem**: The `limits.h` generation step uses `$LFS_TGT-gcc` which may not be in `$PATH` if `$LFS/tools/bin` is not at the front.

**Fix**: Ensure `$LFS_TGT` and `$PATH` are set correctly (switch back to `lfs` user with `su - lfs`), then re-run the step.

---

### Glibc parallel build failure {#glibc-parallel-build-failure}

**Problem**: Glibc 2.43 occasionally fails during `make -j4` or higher due to unresolved Makefile dependencies.

**Error**: Usually a missing symbol or file not found during linking.

**Fix**: Use a single thread:

```bash
make -j1
```

---

### Glibc interpreter path check fails

**Problem**: After building Glibc, the interpreter test shows a wrong path:

```bash
echo 'int main(){}' | aarch64-lfs-linux-gnu-gcc -xc -
aarch64-lfs-linux-gnu-readelf -l a.out | grep interpreter
```

If the output does NOT show `/lib/ld-linux-aarch64.so.1`, the sysroot configuration is wrong.

**Fix**: Check that:
- `--with-sysroot=$LFS` was passed to Glibc's configure
- `$LFS` is set correctly
- The cross-compiler was built with `--with-sysroot=$LFS`

---

## System Packages

### Package fails: "library not found"

**Problem**: A package's configure step says it cannot find a required library (e.g., `libncurses`, `libssl`).

**Fix**: The dependency must be built first. Check the LFS book chapter order. Install the missing library, then re-run the failing package.

---

### Bash replacement — shell exits immediately

**Problem**: After `make install` for Bash 5.3, running `exec /usr/bin/bash --login` exits the shell.

**Fix**: The new Bash is missing a required library. Usually `libreadline` or `libncurses`. Check that Readline 8.3 and Ncurses 6.6 are installed before building Bash.

---

### Python 3.14.3 missing modules (`ssl`, `zlib`)

**Problem**: `python3 -c 'import ssl'` fails after installing Python.

**Fix**: OpenSSL and Zlib must be installed **before** building Python final. Rebuild Python after installing them.

---

## Boot

### Boot drops to emergency shell

**Problem**: System boots but immediately enters emergency mode.

**Diagnosis** (from emergency shell):

```bash
cat /proc/cmdline            # what root= was passed by GRUB
blkid                        # actual UUIDs on disk
cat /etc/fstab               # what fstab expects
```

**Most common cause**: UUID mismatch between `grub.cfg`, `/etc/fstab`, and the actual partition.

**Fix**: Mount the LFS partition from the Debian host, correct the UUID in `/boot/grub/grub.cfg` and `/etc/fstab`, unmount, reboot.

---

### Kernel panic: VFS: Unable to mount root fs

**Problem**: Kernel compiled without ext4 support built-in (was set as `<M>` module instead of `<*>` built-in).

**Fix**:
1. Boot from Debian host
2. Re-enter chroot
3. Go back to the kernel source, run `make menuconfig`
4. Set ext4 to `<*>` (built-in)
5. Rebuild and reinstall: `make -j$(nproc) && make modules_install && cp arch/arm64/boot/Image /boot/vmlinuz-6.19.10-lfs`

---

### GRUB menu does not appear / black screen

**Problem**: VM boots to a black screen or drops to UEFI shell.

**Fix**: GRUB EFI binary not in the fallback path. Reinstall with `--removable`:

```bash
sudo grub-install --target=arm64-efi \
                  --efi-directory=$LFS/boot/efi \
                  --bootloader-id=LFS \
                  --removable \
                  --root-directory=$LFS
```

---

### Systemd fails to start — system hangs at init

**Check**:
1. `/etc/passwd` and `/etc/group` contain the correct entries
2. `/run` is listed in `/etc/fstab` as `tmpfs`
3. `default.target` symlink exists: `ls /etc/systemd/system/default.target`

**Read the journal** from VMware Fusion console:

```bash
journalctl -xb
```

---

## Package Download Issues

Some packages may fail to download from the primary mirrors. Alternative sources:

| Package | Alternative download |
|---|---|
| Expat | <https://github.com/libexpat/libexpat/releases> |
| Gzip | <https://artfiles.org/gnu.org/gzip/> |

For any package: search `ftp.gnu.org`, `ftp.kernel.org`, or the package's official GitHub/GitLab releases page.

---

## Source Version Reference

Always verify versions against the official book: <https://www.linuxfromscratch.org/~xry111/lfs/view/arm64-systemd/>

Any time you see `gcc-14.2.0`, `mpfr-4.2.1`, or `mpc-1.3.1` in other build notes or guides — these are **incorrect** for LFS arm64-r13.0-74. The correct versions are `gcc-15.2.0`, `mpfr-4.2.2`, and `mpc-1.4.0`.
