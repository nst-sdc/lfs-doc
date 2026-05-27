# Host System Verification

Before touching any source code, confirm your Debian 13 ARM64 host has every tool LFS requires at the required version.

## Step 1 — Run the version-check script

Save and run the script provided in this repo:

```bash
bash scripts/version-check.sh
```

Or create it manually — see [scripts/version-check.sh](../../scripts/version-check.sh) for the full content.

A clean run shows no errors and all "OK" lines. Fix anything that reports a version too old or missing before continuing.

## Step 2 — Install missing packages

On Debian 13, install all required build tools:

```bash
sudo apt update
sudo apt install -y \
    build-essential bison gawk texinfo \
    xorriso libssl-dev zlib1g-dev \
    python3 m4 wget curl gparted
```

## Step 3 — Fix `/bin/sh` → `bash`

Debian uses `dash` as the default `/bin/sh`. LFS build scripts rely on bash-specific extensions and will break with dash.

```bash
# Check current symlink
ls -la /bin/sh

# If it points to dash, fix it:
sudo ln -sf bash /bin/sh

# Verify
ls -la /bin/sh
# Expected: /bin/sh -> bash
```

## Step 4 — Verify minimum host versions

| Tool | Minimum required | Debian 13 ships |
|---|---|---|
| Bash | ≥ 3.2 | 5.2 ✓ |
| GCC | ≥ 5.2 | 13.x ✓ |
| Glibc | ≥ 2.11 | 2.36 ✓ |
| Make | ≥ 4.0 | 4.3 ✓ |
| Python3 | ≥ 3.4 | 3.11 ✓ |

Run this to confirm all at once:

```bash
bash --version | head -1
gcc --version | head -1
ldd --version | head -1
make --version | head -1
python3 --version
ld --version | head -1
```

## Checkpoint

| | Verify before moving on |
|---|---|
| ✓ | `version-check.sh` runs with no errors |
| ✓ | `/bin/sh` → `bash`: `ls -la /bin/sh` |
| ✓ | All packages installed: `dpkg -l build-essential bison gawk` |
| ✓ | VM has ≥ 40 GB free on the second disk: `lsblk` |
