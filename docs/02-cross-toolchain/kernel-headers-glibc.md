# Linux 6.19.10 API Headers + Glibc 2.43

## Part A — Linux 6.19.10 API Headers

The kernel headers expose the system call ABI. Glibc uses them to know how to call into the kernel. Install them first.

```bash
cd $LFS/sources
tar xf linux-6.19.10.tar.xz
cd linux-6.19.10

make mrproper    # ensure a clean source tree
make headers
find usr/include -type f ! -name '*.h' -delete
cp -rv usr/include $LFS/usr

ls $LFS/usr/include/linux/
# Should contain: types.h, fs.h, socket.h, ...
```

Remove the source directory:

```bash
cd $LFS/sources && rm -rf linux-6.19.10
```

---

## Part B — Glibc 2.43 (cross-compiled)

This is the C standard library that every binary on your LFS system will link against.

> ⚠️ **Known issue — parallel build race condition**: Glibc 2.43 occasionally fails during parallel compilation due to missing dependency resolution in its Makefiles. If you see intermittent build failures, restrict to a single thread: use `make -j1` instead of `make -j$(nproc)`.

```bash
cd $LFS/sources
tar xf glibc-2.43.tar.xz
cd glibc-2.43

# ARM64 FHS patch
patch -Np1 -i ../glibc-2.43-fhs-1.patch

mkdir -v build && cd build
echo "rootsbindir=/usr/sbin" > configparms

../configure \
    --prefix=/usr \
    --host=$LFS_TGT \
    --build=$(../scripts/config.guess) \
    --enable-kernel=4.19 \
    --with-headers=$LFS/usr/include \
    libc_cv_slibdir=/usr/lib

make -j$(nproc)
make DESTDIR=$LFS install
```

Fix the `ldd` symlink path:

```bash
sed '/RTLDLIST=/s@/usr@@g' -i $LFS/usr/bin/ldd
```

Remove the source directory:

```bash
cd $LFS/sources && rm -rf glibc-2.43
```

## Critical verification

This is the most important checkpoint of the entire cross-toolchain phase:

```bash
echo 'int main(){}' | aarch64-lfs-linux-gnu-gcc -xc -
aarch64-lfs-linux-gnu-readelf -l a.out | grep interpreter
```

The output **must** show:

```
[Requesting program interpreter: /lib/ld-linux-aarch64.so.1]
```

If the path is not under `/lib` or `/usr/lib`, something is wrong with the sysroot configuration. **Do not proceed until this test passes.**

```bash
rm a.out
```

## Checkpoint

| | Verify before moving on |
|---|---|
| ✓ | `ls $LFS/usr/include/linux/` contains header files |
| ✓ | `ls $LFS/usr/lib/libc.so.6` exists |
| ✓ | `ls $LFS/usr/lib/ld-linux-aarch64.so.1` exists (or `ld-2.43.so` symlinked) |
| ✓ | Interpreter test prints `[Requesting program interpreter: /lib/ld-linux-aarch64.so.1]` |
