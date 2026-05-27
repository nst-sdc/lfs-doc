# Remaining System Packages (inside chroot)

Install the remaining packages to complete the userland: text processing, shell, core utilities, editors, network tools, and more.

> This is the day with the most packages. Start early. For each package: extract, configure (with flags from the book), `make -j$(nproc)`, `make install`, remove source dir. If a build fails, read the last 30 lines of output. Missing library = install it first. Wrong flag = check the book.

All commands run **inside the chroot** as root.

---

## Ncurses 6.6

Terminal interface library — required by Bash, Vim, and many others. Build before Bash:

```bash
tar xf ncurses-6.6.tar.gz && cd ncurses-6.6
./configure --prefix=/usr \
    --mandir=/usr/share/man \
    --with-shared \
    --without-debug \
    --without-normal \
    --with-cxx-shared \
    --enable-pc-files \
    --with-pkg-config-libdir=/usr/lib/pkgconfig
make -j$(nproc) && make install
for lib in ncurses form panel menu; do
    rm -vf /usr/lib/lib${lib}.so
    echo "INPUT(-l${lib}w)" > /usr/lib/lib${lib}.so
    ln -sfv ${lib}w.pc /usr/lib/pkgconfig/${lib}.pc
done
ln -sfv libncursesw.so /usr/lib/libcurses.so
cd /sources && rm -rf ncurses-6.6
```

---

## Bash 5.3

> After installing Bash, replace the current running shell with the new binary:

```bash
tar xf bash-5.3.tar.gz && cd bash-5.3
./configure --prefix=/usr \
    --without-bash-malloc \
    --with-installed-readline \
    bash_cv_strtold_broken=no
make -j$(nproc) && make install
exec /usr/bin/bash --login    # replace current shell with new bash
cd /sources && rm -rf bash-5.3
```

---

## Coreutils 9.10

`ls`, `cat`, `cp`, `mv`, `rm`, `mkdir`, `chmod`, `chown`, and ~100 more:

```bash
tar xf coreutils-9.10.tar.xz && cd coreutils-9.10
autoreconf -fiv
FORCE_UNSAFE_CONFIGURE=1 ./configure \
    --prefix=/usr \
    --enable-no-install-program=kill,uptime
make -j$(nproc) && make install
mv -v /usr/bin/chroot /usr/sbin
cd /sources && rm -rf coreutils-9.10
```

---

## Diffutils 3.12

```bash
tar xf diffutils-3.12.tar.xz && cd diffutils-3.12
./configure --prefix=/usr
make -j$(nproc) && make install
cd /sources && rm -rf diffutils-3.12
```

---

## File 5.47

File type detection:

```bash
tar xf file-5.47.tar.gz && cd file-5.47
./configure --prefix=/usr
make -j$(nproc) && make install
cd /sources && rm -rf file-5.47
```

---

## Findutils 4.10.0

```bash
tar xf findutils-4.10.0.tar.xz && cd findutils-4.10.0
./configure --prefix=/usr --localstatedir=/var/lib/locate
make -j$(nproc) && make install
cd /sources && rm -rf findutils-4.10.0
```

---

## Gawk 5.4.0

```bash
tar xf gawk-5.4.0.tar.xz && cd gawk-5.4.0
sed -i '/^LN =/s/=/= ln -r -s -f -v/' Makefile.in
./configure --prefix=/usr
make -j$(nproc) && make install
cd /sources && rm -rf gawk-5.4.0
```

---

## Grep 3.12

```bash
tar xf grep-3.12.tar.xz && cd grep-3.12
./configure --prefix=/usr
make -j$(nproc) && make install
cd /sources && rm -rf grep-3.12
```

---

## Gzip 1.14 and Tar 1.35

Follow standard configure/make/install. Consult Chapter 8 of the LFS book for exact flags.

---

## Sed 4.9

```bash
tar xf sed-4.9.tar.xz && cd sed-4.9
./configure --prefix=/usr
make -j$(nproc) && make install
cd /sources && rm -rf sed-4.9
```

---

## Procps-ng 4.0.6

`ps`, `top`, `kill`, `free`, `vmstat`:

```bash
tar xf procps-ng-4.0.6.tar.xz && cd procps-ng-4.0.6
./configure --prefix=/usr \
    --docdir=/usr/share/doc/procps-ng-4.0.6 \
    --disable-static \
    --disable-kill \
    --with-systemd
make -j$(nproc) && make install
cd /sources && rm -rf procps-ng-4.0.6
```

---

## E2fsprogs 1.47.4

ext4 filesystem tools (`mke2fs`, `fsck.ext4`, `tune2fs`):

```bash
tar xf e2fsprogs-1.47.4.tar.gz && cd e2fsprogs-1.47.4
mkdir -v build && cd build
../configure --prefix=/usr \
    --sysconfdir=/etc \
    --enable-elf-shlibs \
    --disable-libblkid \
    --disable-libuuid \
    --disable-uuidd \
    --disable-fsck
make -j$(nproc) && make install
rm -fv /usr/lib/{libcom_err,libe2p,libext2fs,libss}.a
cd /sources && rm -rf e2fsprogs-1.47.4
```

---

## Util-linux 2.41.3 — Final Build

The full build, replacing the minimal temporary version:

```bash
tar xf util-linux-2.41.3.tar.xz && cd util-linux-2.41.3
./configure --bindir=/usr/bin \
    --libdir=/usr/lib \
    --runstatedir=/run \
    --sbindir=/usr/sbin \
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

## Inetutils 2.7, Less 692, Groff 1.24.1, Man-DB 2.13.1, Kmod 34.2

Follow the standard configure/make/install pattern for each. Consult Chapter 8 of the LFS book for the exact configure flags. These provide hostname, the pager, document formatting, the man viewer, and kernel module loading.

---

## OpenSSL 3.6.1

```bash
tar xf openssl-3.6.1.tar.gz && cd openssl-3.6.1
./Configure --prefix=/usr \
    --openssldir=/etc/ssl \
    --libdir=lib \
    shared \
    zlib-dynamic
make -j$(nproc)
make install
cd /sources && rm -rf openssl-3.6.1
```

---

## Python 3.14.3 — Final Build

Full build with all modules (requires OpenSSL and zlib to already be installed):

```bash
tar xf Python-3.14.3.tar.xz && cd Python-3.14.3
./configure --prefix=/usr \
    --enable-shared \
    --with-system-expat \
    --enable-optimizations
make -j$(nproc) && make install
ln -sv python3.14 /usr/bin/python
cd /sources && rm -rf Python-3.14.3
```

---

## Vim 9.2.0272

```bash
tar xf vim-9.2.0272.tar.gz && cd vim-9.2.0272
echo '#define SYS_VIMRC_FILE "/etc/vimrc"' >> src/feature.h
./configure --prefix=/usr
make -j$(nproc) && make install
cat > /etc/vimrc << "EOF"
" System-wide vimrc
set nocompatible
set backspace=2
syntax on
if (&term == "xterm") || (&term == "putty")
  set background=dark
endif
EOF
cd /sources && rm -rf vim-9.2.0272
```

---

## D-Bus 1.16.2

Required for inter-process communication between system services:

```bash
tar xf dbus-1.16.2.tar.xz && cd dbus-1.16.2
./configure --prefix=/usr \
    --sysconfdir=/etc \
    --localstatedir=/var \
    --runstatedir=/run \
    --enable-user-session \
    --disable-static \
    --disable-doxygen-docs \
    --disable-xml-docs \
    --docdir=/usr/share/doc/dbus-1.16.2 \
    --with-system-socket=/run/dbus/system_bus_socket
make -j$(nproc) && make install
cd /sources && rm -rf dbus-1.16.2
```

---

## Checkpoint

| | Verify before moving on |
|---|---|
| ✓ | `bash --version` prints 5.3 |
| ✓ | `ls --version` prints Coreutils 9.10 |
| ✓ | `python3 --version` prints 3.14.3 |
| ✓ | `python3 -c 'import ssl; import zlib; import readline'` exits without error |
| ✓ | `openssl version` prints OpenSSL 3.6.1 |
| ✓ | `vim --version` prints VIM 9.2.0272 |
| ✓ | `man ls` shows a man page (man-db and groff working) |
| ✓ | `modinfo --version` works (kmod installed) |
