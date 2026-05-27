# Linux From Scratch — ARM64 on macOS Apple Silicon

A practical build guide for [Linux From Scratch](https://www.linuxfromscratch.org/~xry111/lfs/view/arm64-systemd/) version **arm64-r13.0-74 (Systemd edition)**, targeting Apple Silicon Macs running VMware Fusion 13 with Debian 13 ARM64 as the host.

You will compile a complete, bootable Linux operating system — kernel, C library, compiler, init system — entirely from source. No package managers. No binary shortcuts.

---

## Hardware & Software Requirements

### Host machine
| Requirement | Minimum | Recommended |
|---|---|---|
| Mac architecture | Apple Silicon (M-series) | — |
| RAM | 8 GB | 12 GB |
| Free disk space on Mac | 80 GB | 100 GB |

### VMware Fusion VM configuration
| Item | Value |
|---|---|
| VM software | VMware Fusion 13 (free for personal use) |
| Guest OS | Debian 13 "Trixie" ARM64 (netinst ISO) |
| Primary disk | 30 GB (Debian OS) |
| **Second disk** | **40 GB — attached but unformatted** |
| Internet access | Required from inside the VM |

> The second 40 GB disk must be attached before you begin. Partitioning it is the first build step.

---

## Key Package Versions

All versions are from LFS **arm64-r13.0-74 (Systemd edition)**. Total download size is approximately 608 MB.

| Package | Version | Role |
|---|---|---|
| Binutils | 2.46.0 | Assembler and linker |
| GCC | 15.2.0 | C / C++ compiler |
| Glibc | 2.43 | C standard library |
| Linux kernel | 6.19.10 | Kernel |
| Systemd | 260.1 | Init system and service manager |
| GRUB | 2.14 | Bootloader |
| Bash | 5.3 | Shell |
| Python | 3.14.3 | Scripting / build tool |
| Perl | 5.42.2 | Build dependency |
| OpenSSL | 3.6.1 | Cryptography library |
| Coreutils | 9.10 | Core POSIX utilities |
| Util-linux | 2.41.3 | Disk / system utilities |
| E2fsprogs | 1.47.4 | ext4 filesystem tools |
| Shadow | 4.19.4 | User and password management |
| GMP | 6.3.0 | GCC math prerequisite |
| MPFR | 4.2.2 | GCC math prerequisite |
| MPC | 1.4.0 | GCC math prerequisite |

Official book reference: <https://www.linuxfromscratch.org/~xry111/lfs/view/arm64-systemd/>

---

## Build Overview

```
Phase 0 — Setup
  00-setup/   Host requirements, VMware + Debian install, disk setup

Phase 1 — Build Environment
  01-environment/   LFS user, environment variables, source downloads, FHS layout

Phase 2 — Cross-Toolchain (two-pass bootstrap)
  02-cross-toolchain/   Binutils pass 1 → GCC pass 1 → Glibc → Libstdc++ → Binutils pass 2 → GCC pass 2

Phase 3 — Chroot
  03-chroot/   Entering the LFS chroot, initial directory and file setup

Phase 4 — Full System (inside chroot)
  04-system-packages/   Temporary tools → core libraries → GCC final → Systemd → remaining packages

Phase 5 — Boot
  05-boot/   System config files → kernel build → GRUB → first boot
```

---

## Navigation

### Setup
- [Requirements & VMware Setup](docs/00-setup/requirements.md)
- [Host System Verification](docs/00-setup/host-verification.md)
- [Disk Partitioning & Mounting](docs/00-setup/disk-partitioning.md)

### Build Environment
- [LFS User & Environment](docs/01-environment/lfs-user.md)
- [Downloading & Verifying Sources + FHS Layout](docs/01-environment/downloading-sources.md)

### Cross-Toolchain
- [Bootstrap Overview — Why Two Passes?](docs/02-cross-toolchain/overview.md)
- [Binutils 2.46.0 — Pass 1](docs/02-cross-toolchain/binutils-pass1.md)
- [GCC 15.2.0 — Pass 1](docs/02-cross-toolchain/gcc-pass1.md)
- [Linux 6.19.10 API Headers + Glibc 2.43](docs/02-cross-toolchain/kernel-headers-glibc.md)
- [Libstdc++ + Binutils 2.46.0 — Pass 2](docs/02-cross-toolchain/libstdc-binutils-pass2.md)
- [GCC 15.2.0 — Pass 2](docs/02-cross-toolchain/gcc-pass2.md)

### Chroot
- [Entering Chroot + Initial Setup](docs/03-chroot/entering-chroot.md)

### System Packages (inside chroot)
- [Temporary Tools](docs/04-system-packages/temporary-tools.md)
- [Core Libraries](docs/04-system-packages/core-libraries.md)
- [GCC Final + System Utilities + Systemd](docs/04-system-packages/gcc-final-system-utils.md)
- [Remaining Packages](docs/04-system-packages/remaining-packages.md)

### Boot
- [System Configuration Files](docs/05-boot/system-configuration.md)
- [Kernel Compilation](docs/05-boot/kernel-compilation.md)
- [GRUB Bootloader Setup](docs/05-boot/grub-setup.md)
- [First Boot & Verification](docs/05-boot/first-boot.md)

### Reference
- [Common Pitfalls & Fixes](docs/pitfalls.md)
- [Host Verification Script](scripts/version-check.sh)

---

## Important Notes

- Every `make` step uses `make -j$(nproc)` unless stated otherwise.
- After installing each package, **remove the source directory** before moving on.
- The `$LFS` variable (`/mnt/lfs`) must be set in every shell session. See [LFS User & Environment](docs/01-environment/lfs-user.md).
- Do not skip checkpoints. A missed verification on an early step causes silent failures days later.
- Always run as the `lfs` user for the cross-toolchain phase (Days 10–14 equivalent), and as `root` inside chroot for the system-packages phase.
