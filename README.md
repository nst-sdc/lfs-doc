# LFS on Apple Silicon: Build Your Own Linux

![LFS](https://img.shields.io/badge/Linux_From_Scratch-arm64--r13.0--74-0F172A?logo=linux&logoColor=white)
![Host](https://img.shields.io/badge/Host-macOS_Apple_Silicon-111827?logo=apple&logoColor=white)
![VM](https://img.shields.io/badge/VM-VMware_Fusion_13-2563EB?logo=vmware&logoColor=white)
![Guest](https://img.shields.io/badge/Guest-Debian_13_ARM64-A80030?logo=debian&logoColor=white)

This repository is a practical, checkpoint-driven guide for building **Linux From Scratch (arm64-r13.0-74, systemd edition)** on Apple Silicon.

Reference book: <https://www.linuxfromscratch.org/~xry111/lfs/view/arm64-systemd/>

## Why This Guide

- Real host target: Apple Silicon + VMware + Debian ARM64.
- Step-by-step structure by phases, not giant walls of text.
- Verification points to catch failures early.
- Written for repeatability and team sharing.

## Build Pipeline

```mermaid
flowchart LR
  A[00 Setup] --> B[01 Environment]
  B --> C[02 Cross Toolchain]
  C --> D[03 Chroot]
  D --> E[04 System Packages]
  E --> F[05 Boot]
  F --> G[Bootable LFS]
```

## Effort Split by Phase

```mermaid
pie title Relative Build Effort
  "Setup + Host Prep" : 10
  "Environment + Sources" : 10
  "Cross Toolchain" : 30
  "Chroot Entry" : 5
  "System Packages" : 30
  "Boot + Kernel + GRUB" : 15
```

## Requirements Snapshot

### Host machine
| Requirement | Minimum | Recommended |
|---|---|---|
| Mac architecture | Apple Silicon (M-series) | Apple Silicon (M-series) |
| RAM | 8 GB | 12 GB |
| Free disk space on Mac | 80 GB | 100 GB |

### VMware Fusion VM
| Item | Value |
|---|---|
| VM software | VMware Fusion 13 |
| Guest OS | Debian 13 Trixie ARM64 |
| Primary disk | 30 GB (Debian OS) |
| Secondary disk | 40 GB (attached, unformatted) |
| Internet | Required in VM |

## Repo Navigation

### 00 Setup
- [Requirements and VMware Setup](docs/00-setup/requirements.md)
- [Host System Verification](docs/00-setup/host-verification.md)
- [Disk Partitioning and Mounting](docs/00-setup/disk-partitioning.md)

### 01 Environment
- [LFS User and Environment](docs/01-environment/lfs-user.md)
- [Source Downloads, Checksums, FHS Layout](docs/01-environment/downloading-sources.md)

### 02 Cross Toolchain
- [Bootstrap Overview](docs/02-cross-toolchain/overview.md)
- [Binutils Pass 1](docs/02-cross-toolchain/binutils-pass1.md)
- [GCC Pass 1](docs/02-cross-toolchain/gcc-pass1.md)
- [Kernel Headers and Glibc](docs/02-cross-toolchain/kernel-headers-glibc.md)
- [Libstdc++ and Binutils Pass 2](docs/02-cross-toolchain/libstdc-binutils-pass2.md)
- [GCC Pass 2](docs/02-cross-toolchain/gcc-pass2.md)

### 03 Chroot
- [Entering Chroot and Initial Setup](docs/03-chroot/entering-chroot.md)

### 04 System Packages
- [Temporary Tools](docs/04-system-packages/temporary-tools.md)
- [Core Libraries](docs/04-system-packages/core-libraries.md)
- [GCC Final, System Utilities, Systemd](docs/04-system-packages/gcc-final-system-utils.md)
- [Remaining Packages](docs/04-system-packages/remaining-packages.md)

### 05 Boot
- [System Configuration](docs/05-boot/system-configuration.md)
- [Kernel Compilation](docs/05-boot/kernel-compilation.md)
- [GRUB Setup](docs/05-boot/grub-setup.md)
- [First Boot Verification](docs/05-boot/first-boot.md)

### Reference
- [Pitfalls and Fixes](docs/pitfalls.md)
- [Host Verification Script](scripts/version-check.sh)

## Package Baseline

| Component | Version |
|---|---|
| Binutils | 2.46.0 |
| GCC | 15.2.0 |
| Glibc | 2.43 |
| Linux kernel | 6.19.10 |
| Systemd | 260.1 |
| GRUB | 2.14 |

## Guardrails

- Use `make -j$(nproc)` unless a step says otherwise.
- Remove each source directory after install.
- Export `LFS=/mnt/lfs` in every relevant shell.
- Run cross-toolchain steps as `lfs`, and full system steps as `root` inside chroot.
- Do not skip verification commands; they prevent multi-day rework.
