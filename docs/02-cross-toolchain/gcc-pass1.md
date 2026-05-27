# GCC 15.2.0 — Pass 1

A minimal cross-compiler: C and C++ only, no shared libraries, no threads, no libstdc++. This compiler cannot link against Glibc — Glibc does not exist yet on the target. Its only job is to compile Glibc.

Run as the `lfs` user with `$LFS` and `$LFS_TGT` set.

## Step 1 — Extract GCC and its prerequisites

GCC requires GMP, MPFR, and MPC to build. Extract them **into** the GCC source directory so the build system finds them automatically:

```bash
cd $LFS/sources
tar xf gcc-15.2.0.tar.xz
cd gcc-15.2.0

tar xf ../mpfr-4.2.2.tar.xz && mv mpfr-4.2.2 mpfr
tar xf ../gmp-6.3.0.tar.xz  && mv gmp-6.3.0 gmp
tar xf ../mpc-1.4.0.tar.xz  && mv mpc-1.4.0 mpc
```

> ⚠️ The folder names **must** be exactly `mpfr`, `gmp`, `mpc` (without version suffixes). The build system looks for these exact names.

## Step 2 — ARM64 directory patch

This patch tells GCC to install 64-bit libraries into `/lib` instead of `/lib64`, matching the LFS directory layout:

```bash
sed -e '/lp64=/s/lib64/lib/' -i.orig gcc/config/aarch64/t-aarch64-linux
```

## Step 3 — Configure and build

```bash
mkdir -v build && cd build

../configure \
    --target=$LFS_TGT \
    --prefix=$LFS/tools \
    --with-glibc-version=2.43 \
    --with-sysroot=$LFS \
    --with-newlib \
    --without-headers \
    --enable-default-pie \
    --enable-default-ssp \
    --enable-initfini-array \
    --disable-nls \
    --disable-shared \
    --disable-multilib \
    --disable-threads \
    --disable-libatomic \
    --disable-libgomp \
    --disable-libquadmath \
    --disable-libssp \
    --disable-libvtv \
    --disable-libstdcxx \
    --enable-languages=c,c++

make -j$(nproc)
make install
```

## Step 4 — Create the limits.h header

```bash
cd ..
cat gcc/limitx.h gcc/glimits.h gcc/limity.h > \
    $(dirname $(aarch64-lfs-linux-gnu-gcc -print-libgcc-file-name))/include/limits.h
```

Remove the source directory:

```bash
cd $LFS/sources && rm -rf gcc-15.2.0
```

## Key flags explained

| Flag | Purpose |
|---|---|
| `--without-headers` | Build without any C library headers. Compiler cannot link against libc. |
| `--with-newlib` | Pretend a minimal libc (newlib) exists. Prevents the compiler from emitting code that calls libc functions. |
| `--disable-shared` | No shared libraries. Everything links statically. |
| `--disable-threads` | No POSIX thread support (pthreads requires Glibc). |
| `--disable-libstdcxx` | Do not build the C++ standard library (requires Glibc). |
| `--with-glibc-version=2.43` | Tells GCC what Glibc version will be used when Glibc is eventually built. |

## Checkpoint

| | Verify before moving on |
|---|---|
| ✓ | `ls $LFS/tools/bin/aarch64-lfs-linux-gnu-gcc` exists |
| ✓ | `$LFS/tools/bin/aarch64-lfs-linux-gnu-gcc --version` prints GCC 15.2.0 |
| ✓ | `aarch64-lfs-linux-gnu-gcc -dumpmachine` prints `aarch64-lfs-linux-gnu` |
