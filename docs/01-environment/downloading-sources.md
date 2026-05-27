# Downloading & Verifying Sources + FHS Directory Layout

## Part A — Download all source packages

### Step 1 — Create the sources directory

```bash
mkdir -v $LFS/sources
chmod -v a+wt $LFS/sources
```

`chmod a+wt` sets the sticky bit (`t`). On a sticky directory only the file's owner can delete their own files, even if others have write access. This is the same flag used on `/tmp`.

### Step 2 — Download the wget-list and sources

The LFS book provides a `wget-list` file with all source URLs. For the ARM64 Systemd edition, get the wget-list from the arm64 fork resources page or use the standard LFS systemd wget-list (the source packages are identical):

> ⚠️ **Note**: The arm64 fork (`arm64-r13.0-74`) uses the same source tarballs as the standard LFS 12.x/13.x book. Fetch the wget-list from the official arm64 book page:
> <https://www.linuxfromscratch.org/~xry111/lfs/view/arm64-systemd/>
>
> Look for the "wget-list" link on that page. Do **not** use the `wget-list-sysv` (SysV init) list — you are building the Systemd edition.

```bash
cd $LFS/sources

# Download all packages (wget-list URL from the book's resource page):
wget --input-file=wget-list-systemd \
     --continue \
     --directory-prefix=$LFS/sources
```

If individual packages fail, re-download them manually. Common alternative mirrors:
- Expat 2.6.4: <https://github.com/libexpat/libexpat/releases>
- Gzip: <https://artfiles.org/gnu.org/gzip/>

### Step 3 — Verify checksums

```bash
wget <md5sums-url-from-book-page>
md5sum -c md5sums 2>&1 | grep -v OK
```

A clean run produces no output (all files return OK). Any failure means a corrupted download — delete and re-download that file.

### Verify download size

```bash
ls $LFS/sources | wc -l       # should be ~90 files
ls -lh $LFS/sources | sort -k5 -rh | head   # largest: Linux ~145MB, GCC ~94MB
```

---

## Part B — FHS Directory Layout

Create the full Filesystem Hierarchy Standard directory tree under `$LFS` by hand. Run as the `lfs` user with `$LFS` set.

### Step 1 — Basic directory tree

```bash
mkdir -pv $LFS/{etc,var} $LFS/usr/{bin,lib,sbin}
mkdir -pv $LFS/usr/lib/pkgconfig
```

### Step 2 — Symlinks (merged /usr layout)

Modern Linux distributions merge `/bin` and `/usr/bin`. LFS does the same:

```bash
for i in bin lib sbin; do
    ln -sv usr/$i $LFS/$i
done
```

After this: `/mnt/lfs/bin` → `/mnt/lfs/usr/bin`, etc.

### Step 3 — lib64 for ARM64

ARM64 uses 64-bit libraries exclusively:

```bash
mkdir -pv $LFS/lib64
ln -sv lib $LFS/usr/lib64
```

### Step 4 — tools directory

The cross-toolchain installs here. This directory is **not** part of the final LFS system — it is removed at the end.

```bash
mkdir -pv $LFS/tools
```

### Step 5 — Verify the tree

```bash
ls $LFS/
# etc  lib -> usr/lib  lib64  sources  sbin -> usr/sbin  tools  usr  var

ls $LFS/usr/
# bin  lib  lib64 -> lib  sbin
```

### What each directory holds after the build

| Directory | Contents |
|---|---|
| `$LFS/usr/bin` | All user executables: bash, ls, gcc, python3, systemd… |
| `$LFS/usr/lib` | Shared libraries: libc.so, libstdc++.so, libsystemd.so… |
| `$LFS/etc` | System config files: passwd, fstab, hostname… |
| `$LFS/var` | Runtime variable data: /var/log/journal, /var/cache… |
| `$LFS/tools` | Temporary cross-toolchain only. Not in the final booted system. |

## Checkpoint

| | Verify before moving on |
|---|---|
| ✓ | `ls $LFS/sources \| wc -l` — at least 90 files |
| ✓ | `md5sum -c md5sums` shows no failures |
| ✓ | `ls $LFS` shows: `etc lib lib64 sources sbin tools usr var` |
| ✓ | `ls -la $LFS/bin` shows it is a symlink pointing to `usr/bin` |
| ✓ | `ls -la $LFS/usr/lib64` shows it is a symlink pointing to `lib` |
| ✓ | `$LFS/tools` directory exists |
| ✓ | All directories owned by `lfs` user: `ls -la $LFS` |
