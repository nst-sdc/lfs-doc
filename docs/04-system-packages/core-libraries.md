# Core Libraries (inside chroot)

These are the final production versions of the core libraries — they will be present in the system you boot. Build order matters: Glibc must come before packages that link against it.

All commands run **inside the chroot** as root.

---

## Man-pages

Install first — no compilation needed:

```bash
tar xf man-pages-6.17.tar.xz && cd man-pages-6.17
rm -v man3/crypt*.3
make prefix=/usr install
cd /sources && rm -rf man-pages-6.17
```

---

## Iana-Etc

Provides `/etc/services` and `/etc/protocols` — required by networking software:

```bash
tar xf iana-etc-20260327.tar.gz && cd iana-etc-20260327
cp services protocols /etc
cd /sources && rm -rf iana-etc-20260327
```

---

## Glibc 2.43 — Final Native Build

This replaces the cross-compiled Glibc from the toolchain phase with the final native version.

> ⚠️ If you experience intermittent build failures, use `make -j1` instead of `make -j$(nproc)`. See [Glibc parallel build issue](../pitfalls.md#glibc-parallel-build-failure).

```bash
tar xf glibc-2.43.tar.xz && cd glibc-2.43
patch -Np1 -i ../glibc-2.43-fhs-1.patch

mkdir -v build && cd build
echo "rootsbindir=/usr/sbin" > configparms

../configure \
    --prefix=/usr \
    --disable-werror \
    --enable-kernel=4.19 \
    --enable-stack-protector=strong \
    --disable-nscd \
    libc_cv_slibdir=/usr/lib

make -j$(nproc)
make check 2>&1 | tee /root/glibc-check.log    # some test failures are expected
make install
sed '/RTLDLIST=/s@/usr@@g' -i /usr/bin/ldd
cd /sources && rm -rf glibc-2.43
```

---

## Zlib 1.3.2

```bash
tar xf zlib-1.3.2.tar.gz && cd zlib-1.3.2
./configure --prefix=/usr
make -j$(nproc) && make install
rm -fv /usr/lib/libz.a
cd /sources && rm -rf zlib-1.3.2
```

---

## Bzip2 1.0.8

```bash
tar xf bzip2-1.0.8.tar.gz && cd bzip2-1.0.8
patch -Np1 -i ../bzip2-1.0.8-install_docs-1.patch
sed -i 's@\(ln -s -f \)$(PREFIX)/bin/@\1@' Makefile
sed -i "s@(PREFIX)/man@(PREFIX)/share/man@g" Makefile
make -f Makefile-libbz2_so
make clean
make -j$(nproc)
make PREFIX=/usr install
cp -av libbz2.so.* /usr/lib
ln -sv libbz2.so.1.0.8 /usr/lib/libbz2.so
cp -v bzip2-shared /usr/bin/bzip2
for i in /usr/bin/{bzcat,bunzip2}; do
    ln -sfv bzip2 $i
done
rm -fv /usr/lib/libbz2.a
cd /sources && rm -rf bzip2-1.0.8
```

---

## Xz 5.8.3

```bash
tar xf xz-5.8.3.tar.xz && cd xz-5.8.3
./configure --prefix=/usr \
    --disable-static \
    --docdir=/usr/share/doc/xz-5.8.3
make -j$(nproc) && make install
cd /sources && rm -rf xz-5.8.3
```

---

## Zstd 1.5.7

```bash
tar xf zstd-1.5.7.tar.gz && cd zstd-1.5.7
make -j$(nproc) prefix=/usr
make prefix=/usr install
rm -v /usr/lib/libzstd.a
cd /sources && rm -rf zstd-1.5.7
```

---

## Lz4 1.10.0

```bash
tar xf lz4-1.10.0.tar.gz && cd lz4-1.10.0
make -j$(nproc) PREFIX=/usr BUILD_STATIC=no
make PREFIX=/usr BUILD_STATIC=no install
cd /sources && rm -rf lz4-1.10.0
```

---

## Readline 8.3

Provides interactive line editing for bash, Python, and other tools:

```bash
tar xf readline-8.3.tar.gz && cd readline-8.3
sed -i '/MV.*old/d' Makefile.in
sed -i '/{OLDSUFF}/c:' support/shlib-install
sed -i 's/-Wl,-rpath,[^ ]*//' support/shobj-conf
./configure --prefix=/usr --disable-static --with-curses
make SHLIB_LIBS="-lncursesw" -j$(nproc)
make SHLIB_LIBS="-lncursesw" install
cd /sources && rm -rf readline-8.3
```

---

## M4 1.4.21

```bash
tar xf m4-1.4.21.tar.xz && cd m4-1.4.21
./configure --prefix=/usr
make -j$(nproc) && make install
cd /sources && rm -rf m4-1.4.21
```

---

## Bc 7.0.3 and Flex 2.6.4

Consult Chapter 8 of the LFS book for the exact configure flags for these packages. Install them in order before proceeding.

---

## Checkpoint

| | Verify before moving on |
|---|---|
| ✓ | `ls /usr/share/man/man1/ls.1` exists (man-pages installed) |
| ✓ | Final Glibc: `strings /usr/lib/libc.so.6 \| grep 'GNU C Library'` shows 2.43 |
| ✓ | `ls /usr/lib/libz.so.1` exists |
| ✓ | `ls /usr/lib/libreadline.so` exists |
| ✓ | `python3 -c 'import readline'` exits without error |
