# GCC 15.2.0 — Pass 2

Build the full GCC: C and C++, shared libraries, threads. This is the compiler the LFS system will use after chroot.

Run as the `lfs` user with `$LFS` and `$LFS_TGT` set.

## Step 1 — Extract GCC and prerequisites

```bash
cd $LFS/sources
rm -rf gcc-15.2.0
tar xf gcc-15.2.0.tar.xz
cd gcc-15.2.0

tar xf ../mpfr-4.2.2.tar.xz && mv mpfr-4.2.2 mpfr
tar xf ../gmp-6.3.0.tar.xz  && mv gmp-6.3.0 gmp
tar xf ../mpc-1.4.0.tar.xz  && mv mpc-1.4.0 mpc
```

## Step 2 — ARM64 patches

```bash
sed -e '/lp64=/s/lib64/lib/' -i.orig gcc/config/aarch64/t-aarch64-linux

sed '/thread_header =/s/@.*@/gthr-posix.h/' \
    -i libgcc/Makefile.in libstdc++-v3/include/Makefile.in
```

The second `sed` tells GCC to use POSIX threads (the standard pthreads implementation) now that Glibc is available.

## Step 3 — Configure and build

```bash
mkdir -v build && cd build

../configure \
    --build=$(../config.guess) \
    --host=$LFS_TGT \
    --target=$LFS_TGT \
    LDFLAGS_FOR_TARGET=-L$PWD/$LFS_TGT/libgcc \
    --prefix=/usr \
    --with-build-sysroot=$LFS \
    --enable-default-pie \
    --enable-default-ssp \
    --enable-initfini-array \
    --disable-nls \
    --disable-multilib \
    --disable-libatomic \
    --disable-libgomp \
    --disable-libquadmath \
    --disable-libssp \
    --disable-libvtv \
    --enable-languages=c,c++

make -j$(nproc)
make DESTDIR=$LFS install

ln -sv cpp $LFS/usr/bin/cc
```

Remove the source directory:

```bash
cd $LFS/sources && rm -rf gcc-15.2.0
```

## What changed from Pass 1

| Feature | Pass 1 | Pass 2 |
|---|---|---|
| Languages | C only | C and C++ |
| Shared libraries | Disabled | Enabled |
| Thread support | Disabled | Enabled (POSIX threads) |
| libstdc++ | Not built | Built |
| Links against | Nothing (newlib shim) | Glibc 2.43 |

## Checkpoint

| | Verify before moving on |
|---|---|
| ✓ | `aarch64-lfs-linux-gnu-gcc --version` prints GCC 15.2.0 |
| ✓ | The compiler targets the correct architecture (proceed to next step to verify inside chroot) |

After GCC Pass 2, the cross-toolchain is complete. The next step is entering the chroot environment.
