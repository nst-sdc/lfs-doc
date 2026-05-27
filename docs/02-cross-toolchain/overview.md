# Cross-Toolchain Bootstrap — Why Two Passes?

## The chicken-and-egg problem

Building a new GCC and Glibc from scratch presents a circular dependency:

- GCC needs Glibc headers to compile programs that use libc functions
- Glibc needs GCC to be compiled at all

You cannot build either one first without the other existing.

## The two-pass solution

**Pass 1 — Minimal cross-compiler (no Glibc)**

Build a stripped-down GCC that:
- Compiles **C only** (no C++)
- Has **no shared libraries**
- Has **no thread support**
- Links against **no Glibc at all** (`--without-headers`, `--with-newlib`)

This compiler cannot produce complete programs. It can only compile Glibc itself.

**Glibc build**

Use the Pass 1 GCC to compile Glibc 2.43. The C standard library now exists for the LFS target.

**Pass 2 — Full compiler (against the new Glibc)**

Rebuild GCC as a full compiler — C and C++, shared libraries, threads — linked against the Glibc you just built. This is the compiler the LFS system will actually use.

## Why cross-compile at all?

Your host is Debian 13 ARM64. Your LFS target is also ARM64. They are the **same architecture** but **different Glibc versions** (different library paths, different ABIs at the binary level). The host compiler and libraries must not leak into your LFS build.

The cross-toolchain uses the target triple `aarch64-lfs-linux-gnu` to keep the two systems separate:
- Tools named `aarch64-lfs-linux-gnu-gcc` are the cross-compiler
- Tools installed to `$LFS/tools/bin` are for the cross-compilation phase only
- After entering chroot, only the LFS-native tools are used

## Build order for this phase

| Step | File |
|---|---|
| 1 | [Binutils 2.46.0 — Pass 1](binutils-pass1.md) |
| 2 | [GCC 15.2.0 — Pass 1](gcc-pass1.md) |
| 3 | [Linux 6.19.10 API Headers + Glibc 2.43](kernel-headers-glibc.md) |
| 4 | [Libstdc++ + Binutils 2.46.0 — Pass 2](libstdc-binutils-pass2.md) |
| 5 | [GCC 15.2.0 — Pass 2](gcc-pass2.md) |

> All builds in this phase run as the `lfs` user: `su - lfs`

## General pattern for every package

```bash
cd $LFS/sources
tar xf <package>.tar.*
cd <package>/
mkdir -v build && cd build
../configure [flags]
make -j$(nproc)
make install
cd $LFS/sources && rm -rf <package>/
```

Always remove the source directory after installation. This prevents stale files from interfering with later builds.
