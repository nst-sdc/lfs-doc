# GCC Final + System Utilities + Systemd 260.1 (inside chroot)

This is the longest build session. GCC alone takes 30–45 minutes. Start early and let builds run while you prepare other steps.

All commands run **inside the chroot** as root.

---

## GCC Prerequisites: GMP 6.3.0, MPFR 4.2.2, MPC 1.4.0

Build in strict order — MPFR depends on GMP, MPC depends on both:

```bash
# GMP
tar xf gmp-6.3.0.tar.xz && cd gmp-6.3.0
./configure --prefix=/usr --enable-cxx --disable-static
make -j$(nproc) && make install
cd /sources && rm -rf gmp-6.3.0

# MPFR
tar xf mpfr-4.2.2.tar.xz && cd mpfr-4.2.2
./configure --prefix=/usr --disable-static --enable-thread-safe \
    --docdir=/usr/share/doc/mpfr-4.2.2
make -j$(nproc) && make install
cd /sources && rm -rf mpfr-4.2.2

# MPC
tar xf mpc-1.4.0.tar.xz && cd mpc-1.4.0
./configure --prefix=/usr --disable-static
make -j$(nproc) && make install
cd /sources && rm -rf mpc-1.4.0
```

---

## GCC 15.2.0 — Final Native Build

The compiler that ships with your LFS system. Build takes 30–45 minutes.

```bash
tar xf gcc-15.2.0.tar.xz && cd gcc-15.2.0

tar xf ../mpfr-4.2.2.tar.xz && mv mpfr-4.2.2 mpfr
tar xf ../gmp-6.3.0.tar.xz  && mv gmp-6.3.0 gmp
tar xf ../mpc-1.4.0.tar.xz  && mv mpc-1.4.0 mpc

sed -e '/lp64=/s/lib64/lib/' -i.orig gcc/config/aarch64/t-aarch64-linux

mkdir -v build && cd build
../configure \
    --prefix=/usr \
    --enable-languages=c,c++ \
    --enable-default-pie \
    --enable-default-ssp \
    --enable-initfini-array \
    --disable-multilib \
    --disable-bootstrap \
    --disable-fixincludes \
    --with-system-zlib

make -j$(nproc)
make install

ln -svr /usr/bin/cpp /usr/lib
ln -sv gcc.real /usr/bin/cc
mkdir -pv /usr/share/gdb/auto-load/usr/lib
mv -v /usr/lib/*gdb.py /usr/share/gdb/auto-load/usr/lib

cd /sources && rm -rf gcc-15.2.0
```

Verify the native compiler:

```bash
echo 'int main(){}' | gcc -xc - && ./a.out && echo 'native compile works'
gcc -v 2>&1 | grep Target    # should print: aarch64-pc-linux-gnu
rm a.out
```

---

## Shadow 4.19.4 — User Management

Provides `useradd`, `groupadd`, `passwd`, and related tools:

```bash
tar xf shadow-4.19.4.tar.xz && cd shadow-4.19.4
pwconv && grpconv
sed -i 's/yes/no/' etc/login.defs
./configure \
    --sysconfdir=/etc \
    --disable-static \
    --with-{b,yes}crypt \
    --without-libbsd \
    --with-group-name-max-length=32
make -j$(nproc)
make exec_prefix=/usr install
make -C man install-man

passwd root    # set root password now
cd /sources && rm -rf shadow-4.19.4
```

---

## Systemd 260.1

Systemd is the init system (PID 1), service manager, log daemon (journald), and device manager (udevd).

**Prerequisites** — ensure all of these are installed before starting:
- Glibc 2.43 (final)
- libcap
- Perl 5.42.2
- Python 3.14.3
- Jinja2 and MarkupSafe (Python packages)
- pkg-config

```bash
tar xf systemd-260.1.tar.gz && cd systemd-260.1

patch -Np1 -i ../systemd-260.1-upstream_fixes-1.patch

sed -i -e 's/GROUP="render"/GROUP="video"/' \
       -e 's/GROUP="sgx", //' rules.d/50-udev-default.rules.in

mkdir -v build && cd build

meson setup .. \
    --prefix=/usr \
    --buildtype=release \
    -D default-dnssec=no \
    -D firstboot=false \
    -D install-tests=false \
    -D ldconfig=false \
    -D sysusers=false \
    -D rpmmacrosdir=no \
    -D homed=disabled \
    -D userdb=false \
    -D man=disabled \
    -D mode=release \
    -D pamconfdir=no \
    -D dev-kvm-mode=0660 \
    -D nobody-group=nogroup \
    -D sysupdate=disabled \
    -D ukify=disabled \
    -D docdir=/usr/share/doc/systemd-260.1

ninja -j$(nproc)
ninja install

cd /sources && rm -rf systemd-260.1
```

### Configure Systemd after installation

```bash
# Set the default boot target to multi-user (no GUI)
ln -sfv /lib/systemd/system/multi-user.target \
        /etc/systemd/system/default.target

# Disable getty on serial console (VMware)
ln -sfv /dev/null /etc/systemd/system/serial-getty@ttyS0.service
```

---

## Network configuration — systemd-networkd

> ⚠️ **Interface name**: The interface name `ens160` is typical for VMware ESXi. In VMware Fusion with Debian ARM64, the interface is likely named differently (e.g., `enp0s1`, `eth0`, or similar). Check the actual name inside your running Debian VM with `ip link show` before creating this file, and substitute the correct name.

```bash
# Create DHCP config for your network interface (replace ens160 with your actual interface name)
cat > /etc/systemd/network/10-eth.network << "EOF"
[Match]
Name=<your-interface-name>

[Network]
DHCP=ipv4

[DHCPv4]
UseDomains=true
EOF

# DNS resolution via systemd-resolved
ln -sfv /run/systemd/resolve/stub-resolv.conf /etc/resolv.conf
```

---

## Checkpoint

| | Verify before moving on |
|---|---|
| ✓ | `gcc --version` prints GCC 15.2.0 (native) |
| ✓ | `gcc -v 2>&1 \| grep Target` prints `aarch64-pc-linux-gnu` |
| ✓ | `echo 'int main(){}' \| gcc -xc - && ./a.out` succeeds |
| ✓ | `ls /usr/lib/systemd/systemd` exists |
| ✓ | `ls /etc/systemd/system/default.target` points to `multi-user.target` |
