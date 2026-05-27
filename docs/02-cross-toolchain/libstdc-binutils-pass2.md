# Libstdc++ + Binutils 2.46.0 — Pass 2

## Part A — Libstdc++ (from the GCC 15.2.0 source tree)

Build the C++ standard library against the Glibc you just installed, so C++ programs can run on the LFS target.

```bash
cd $LFS/sources/gcc-15.2.0
mkdir -v build-libstdc++ && cd build-libstdc++

../libstdc++-v3/configure \
    --host=$LFS_TGT \
    --build=$(../config.guess) \
    --prefix=/usr \
    --disable-multilib \
    --disable-nls \
    --disable-libstdcxx-pch \
    --with-gxx-include-dir=/tools/$LFS_TGT/include/c++/15.2.0

make -j$(nproc)
make DESTDIR=$LFS install

# Remove libtool archives — not needed
rm -v $LFS/usr/lib/lib{stdc++{,exp},supc++}.la
```

---

## Part B — Binutils 2.46.0 — Pass 2

Rebuild Binutils with a working C library so the linker can produce complete final binaries.

```bash
cd $LFS/sources
rm -rf binutils-2.46.0
tar xf binutils-2.46.0.tar.xz
cd binutils-2.46.0

sed '6009s/$add_dir//' -i ltmain.sh

mkdir -v build && cd build

../configure \
    --prefix=/usr \
    --build=$(../config.guess) \
    --host=$LFS_TGT \
    --disable-nls \
    --enable-shared \
    --enable-gprofng=no \
    --disable-werror \
    --enable-64-bit-bfd \
    --enable-new-dtags \
    --enable-default-hash-style=gnu

make -j$(nproc)
make DESTDIR=$LFS install

# Remove static archives not needed in the final system
rm -v $LFS/usr/lib/lib{bfd,ctf,ctf-nobfd,gprofng,opcodes,sframe}.{a,la}
```

Remove the source directory:

```bash
cd $LFS/sources && rm -rf binutils-2.46.0
```

## Checkpoint

| | Verify before moving on |
|---|---|
| ✓ | `ls $LFS/usr/lib/libstdc++.so.6` exists |
| ✓ | `ls $LFS/usr/bin/ld` exists (native linker in the LFS target) |
