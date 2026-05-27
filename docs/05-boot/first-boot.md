# First Boot & Verification

The final steps before booting: strip binaries, unmount filesystems, exit chroot, and start your LFS system.

---

## Step 1 — Strip debug symbols (inside chroot)

Reduce the system size by removing debug symbols from binaries. Do this carefully — stripping the wrong libraries can break the system:

```bash
save_usrlib="$(cd /usr/lib; ls ld-linux*[^g])"
save_usrlib="$save_usrlib libc.so.? libthread_db.so.? libquadmath.so.?.* libstdc++.so.?.*"

cd /usr/lib
for LIB in $save_usrlib; do
    objcopy --only-keep-debug --compress-debug-sections=zlib $LIB $LIB.dbg
    cp $LIB /tmp/$LIB
    strip --strip-unneeded /tmp/$LIB
    objcopy --add-gnu-debuglink=$LIB.dbg /tmp/$LIB
    install -vm755 /tmp/$LIB /usr/lib
    rm /tmp/$LIB
done
unset LIB save_usrlib

find /usr/lib -type f -name '*.a' \
    -exec strip --strip-debug {} \;
find /usr/{bin,sbin,libexec} -type f \
    -exec strip --strip-all {} \; 2>/dev/null || true
```

---

## Step 2 — Exit chroot and unmount filesystems

```bash
exit    # exit chroot
```

From the Debian host, unmount in reverse order:

```bash
sudo umount $LFS/dev/pts
sudo umount $LFS/{sys,proc,run,dev}
sudo umount $LFS/boot/efi    # if UEFI — skip if BIOS
sudo umount $LFS
```

---

## Step 3 — Boot into LFS

In VMware Fusion:
1. Shut down the VM completely
2. Go to VM settings and change the boot order to boot from the second disk (`/dev/sdb`) first — **or** select it from the GRUB boot menu at startup
3. Start the VM

A successful boot looks like:

```
[    0.000000] Booting Linux on physical CPU 0x0000000000 [0x610f0000]...
[  OK  ] Started Journal Service.
[  OK  ] Reached target Network (Pre).
[  OK  ] Reached target Multi-User System.

Linux From Scratch 13.0 ARM64 lfs /dev/ttyS0

lfs login:
```

Log in as `root` with the password you set during the Shadow installation.

---

## Step 4 — Verify the running system

```bash
uname -r
# Expected: 6.19.10-lfs

systemctl status
# Expected: State: running, Jobs: 0 queued

df -h
# Should show / mounted on /dev/sdb2 (or your root partition) with available space

journalctl -b --no-pager | head -50
# Boot log — look for any failed units
```

---

## Debugging common boot failures

### System drops to emergency shell

**Most likely cause**: wrong root UUID in `grub.cfg` or `/etc/fstab`.

From the emergency shell:

```bash
cat /proc/cmdline           # see what root= was passed
blkid                       # see actual UUIDs on all disks
```

Mount the LFS partition and fix the UUID in `/boot/grub/grub.cfg` and `/etc/fstab`, then reboot.

---

### Kernel panic: VFS: Unable to mount root fs

The kernel was built without ext4 support built-in (as a module instead of built-in).

Fix: Boot from Debian host, re-enter chroot, reconfigure the kernel with ext4 as `<*>` (not `<M>`), rebuild, reinstall.

---

### Systemd fails to start / system hangs at init

Check:
- `/etc/passwd` and `/etc/group` contain the correct entries (created in the chroot setup step)
- `/run` is mounted as `tmpfs` in `/etc/fstab`
- Connect via VMware Fusion console and read the journal: `journalctl -xb`

---

### Black screen / no GRUB menu

The EFI binary was not installed to the fallback path.

Fix: Boot from Debian host, reinstall GRUB with `--removable`:

```bash
sudo mount /dev/sdb1 $LFS/boot/efi
sudo grub-install --target=arm64-efi \
                  --efi-directory=$LFS/boot/efi \
                  --bootloader-id=LFS \
                  --removable \
                  --root-directory=$LFS
```

---

## Final verification checklist

| | Verify |
|---|---|
| ✓ | `uname -r` prints `6.19.10-lfs` |
| ✓ | `systemctl status` shows State: running |
| ✓ | `df -h` shows root filesystem mounted and accessible |
| ✓ | `gcc --version` prints GCC 15.2.0 |
| ✓ | `python3 --version` prints 3.14.3 |
| ✓ | `bash --version` prints 5.3 |
| ✓ | `journalctl -b` shows no failed units |
| ✓ | You can log in as root and run commands |
