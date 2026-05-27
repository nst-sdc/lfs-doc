# Temporary Tools (inside chroot)

These packages are built inside the chroot and used only during the remaining build process. Some will be replaced by their final versions in later steps.

All commands in this section run **inside the chroot** as root.

## General build pattern

```bash
cd /sources
tar xf <package>.tar.*
cd <package>/
./configure --prefix=/usr [other flags]
make -j$(nproc)
make install
cd /sources && rm -rf <package>/
```

---

## Gettext

> ⚠️ **Version note**: The source document listed "Gettext 1.0" which is incorrect — Gettext has not reached version 1.0. The LFS arm64-r13.0-74 book specifies the correct version. Verify the exact version in the [official book](https://www.linuxfromscratch.org/~xry111/lfs/view/arm64-systemd/) before building. Only the `msgfmt`, `msgmerge`, and `xgettext` binaries are needed at this stage.

```bash
tar xf gettext-<version>.tar.xz && cd gettext-<version>
./configure --disable-shared
make -j$(nproc)
cp -v gettext-tools/src/{msgfmt,msgmerge,xgettext} /usr/bin
cd /sources && rm -rf gettext-<version>
```

---

## Bison 3.8.2

Parser generator required by several packages:

```bash
tar xf bison-3.8.2.tar.xz && cd bison-3.8.2
./configure --prefix=/usr --docdir=/usr/share/doc/bison-3.8.2
make -j$(nproc) && make install
cd /sources && rm -rf bison-3.8.2
```

---

## Perl 5.42.2

Required by many build systems:

```bash
tar xf perl-5.42.2.tar.xz && cd perl-5.42.2
sh Configure -des -Dprefix=/usr -Dvendorprefix=/usr \
    -Dprivlib=/usr/lib/perl5/5.42/core_perl \
    -Darchlib=/usr/lib/perl5/5.42/core_perl \
    -Dsitelib=/usr/lib/perl5/5.42/site_perl \
    -Dsitearch=/usr/lib/perl5/5.42/site_perl \
    -Dvendorlib=/usr/lib/perl5/5.42/vendor_perl \
    -Dvendorarch=/usr/lib/perl5/5.42/vendor_perl
make -j$(nproc) && make install
cd /sources && rm -rf perl-5.42.2
```

---

## Python 3.14.3 (temporary)

A minimal build — only needed to run Meson and other build tools. A full build with all modules comes later.

```bash
tar xf Python-3.14.3.tar.xz && cd Python-3.14.3
./configure --prefix=/usr --enable-shared --without-ensurepip
make -j$(nproc) && make install
cd /sources && rm -rf Python-3.14.3
```

---

## Texinfo

Required to install info pages for later packages:

```bash
tar xf texinfo-<version>.tar.xz && cd texinfo-<version>
./configure --prefix=/usr
make -j$(nproc) && make install
cd /sources && rm -rf texinfo-<version>
```

---

## Util-linux (minimal)

Provides `mount`, `umount`, `lsblk`, `mkfs` during the build:

```bash
tar xf util-linux-2.41.3.tar.xz && cd util-linux-2.41.3
./configure --libdir=/usr/lib \
    --runstatedir=/run \
    --disable-chfn-chsh \
    --disable-login \
    --disable-nologin \
    --disable-su \
    --disable-setpriv \
    --disable-runuser \
    --disable-pylibmount \
    --disable-static \
    --disable-liblastlog2 \
    --without-python \
    ADJTIME_PATH=/var/lib/hwclock/adjtime \
    --docdir=/usr/share/doc/util-linux-2.41.3
make -j$(nproc) && make install
cd /sources && rm -rf util-linux-2.41.3
```

---

## Checkpoint

| | Verify before moving on |
|---|---|
| ✓ | `bison --version` prints Bison 3.8.2 |
| ✓ | `perl -e 1` exits with code 0 (no error) |
| ✓ | `python3 --version` prints Python 3.14.3 |
| ✓ | `mount --version` works (from util-linux) |
| ✓ | `msgfmt --version` works (from gettext) |
