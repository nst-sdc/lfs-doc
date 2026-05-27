# Requirements & VMware Fusion Setup

## Hardware Requirements

| Item | Minimum | Recommended |
|---|---|---|
| Mac architecture | Apple Silicon (M-series) | — |
| RAM | 8 GB | 12 GB |
| Free disk space on Mac | 80 GB | 100 GB |

## Software Requirements

| Item | Details |
|---|---|
| VM software | VMware Fusion 13 (free for personal use) |
| Guest OS ISO | Debian 13 "Trixie" ARM64 — official netinst (web) ISO from debian.org |

## VMware Fusion VM Configuration

### Disk layout (mandatory)

| Disk | Size | Purpose |
|---|---|---|
| Primary disk | 30 GB | Debian 13 OS |
| **Second disk** | **40 GB** | **LFS partition — attach unformatted** |

The second 40 GB disk must be attached to the VM but left completely unformatted before you start. You will partition it yourself as one of the first build steps.

### Recommended VM settings

- CPUs: 2 (4 if available — parallel builds use all cores)
- RAM: 8 GB minimum inside the VM
- Network adapter: NAT (internet access required to download sources)

## Installing Debian 13 ARM64

1. Download the official Debian 13 "Trixie" netinst ISO for ARM64 from [debian.org](https://www.debian.org/distrib/netinst).
2. In VMware Fusion, create a new VM. Choose "Install from disc or image" and select the ISO.
3. Assign the primary 30 GB disk.
4. After installation, shut down the VM and add a second empty 40 GB virtual disk via VM settings.
5. Start the VM. Run `lsblk` to confirm both disks are visible.

Expected `lsblk` output:
```
sda    30G   (Debian OS)
sdb    40G   (empty — this is your LFS disk)
```

> If the disks are named `vda`/`vdb` instead of `sda`/`sdb`, substitute accordingly throughout all build steps.

## Terminal Commands You Must Know

You must be able to use all of the following without looking them up before starting the build.

```
cd  ls  pwd  sudo  mkdir  touch  curl  wget  echo  cat  grep  tar  chmod  chown  export  man
```

If any are unfamiliar, practice on your Debian VM before proceeding.
