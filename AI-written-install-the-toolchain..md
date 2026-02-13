# 🛠️ Building an STM32MP157 ARM Cross‑Compiler Toolchain  
**GCC 13.2.0 · glibc 2.38 · Linux Headers 6.6 · Binutils 2.40**

## Overview
We are upgrading our Linux ecosystem from **STMicro v4.1 → v6.6**, which requires a modern cross‑compiler capable of building Linux kernel 6.x and associated userland. The existing Nerves toolchain (GCC 9.2.0) and Ubuntu’s packaged `gcc-arm-linux-gnueabihf` are too old and lack support for required kernel build flags.   We will install the toolchain locally for use with clangd while doing kernel modifications.

This document describes how to build a modern, optimized **ARM hard‑float (arm-linux-gnueabihf)** toolchain tuned specifically for the **STM32MP157 (Cortex‑A7)**.

---

# ✔️ Target Architecture: STM32MP157

| Component | Value |
|----------|-------|
| CPU | ARM Cortex‑A7 |
| Architecture | ARMv7‑A |
| FPU | VFPv4‑D16 |
| ABI | Hard‑float (gnueabihf) |

The toolchain is tuned accordingly.

---

# 📦 1. Install Dependencies & Remove Old Toolchains

```bash
sudo apt update
sudo apt install -y \
  build-essential git wget curl texinfo bison flex gawk \
  libgmp-dev libmpfr-dev libmpc-dev zlib1g-dev libisl-dev \
  libncurses5-dev libc6-dev-i386

sudo apt purge -y gcc-arm-linux-gnueabihf binutils-arm-linux-gnueabihf || true
```

---

# 🌍 2. Environment Setup

```bash
export TARGET=arm-linux-gnueabihf
export PREFIX=$HOME/arm-cross-toolchain
export JOBS=$(nproc)
export PATH=$PREFIX/bin:$PATH

mkdir -p $HOME/arm-toolchain-build/{src,build}
cd $HOME/arm-toolchain-build
```

---

# 📥 3. Download Sources

### Binutils
```bash
cd src
wget -c https://ftp.gnu.org/gnu/binutils/binutils-2.40.tar.xz
tar xf binutils-2.40.tar.xz
```

### GCC
```bash
wget -c https://ftp.gnu.org/gnu/gcc/gcc-13.2.0/gcc-13.2.0.tar.xz
tar xf gcc-13.2.0.tar.xz
cd gcc-13.2.0
contrib/download_prerequisites
cd ..
```

### Linux Headers & glibc
```bash
git clone --branch v6.6 --depth 1 \
  https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git linux-headers

wget -c https://ftp.gnu.org/gnu/glibc/glibc-2.38.tar.xz
tar xf glibc-2.38.tar.xz

cd ..
```

---

# 🔧 4. Build Binutils

```bash
mkdir -p build/binutils
cd build/binutils

../../src/binutils-2.40/configure \
  --target=$TARGET \
  --prefix=$PREFIX \
  --disable-nls \
  --disable-werror \
  --disable-multilib

make -j"$JOBS"
make install -j"$JOBS"

cd ../..
```

---

# 🏗️ 5. Bootstrap GCC (Stage 1) + libgcc

```bash
mkdir -p build/gcc-bootstrap
cd build/gcc-bootstrap

../../src/gcc-13.2.0/configure \
  --target=$TARGET \
  --prefix=$PREFIX \
  --disable-nls \
  --disable-multilib \
  --enable-languages=c \
  --without-headers \
  --disable-shared \
  --disable-threads \
  --disable-libatomic \
  --disable-libgomp \
  --disable-libquadmath \
  --disable-libssp \
  --disable-libvtv \
  --disable-libstdcxx \
  --with-arch=armv7-a \
  --with-cpu=cortex-a7 \
  --with-fpu=vfpv4-d16 \
  --with-float=hard \
  --with-abi=aapcs-linux

make -j"$JOBS" all-gcc
make install-gcc -j"$JOBS"

make -j"$JOBS" all-target-libgcc
make install-target-libgcc -j"$JOBS"

cd ../..
```

---

# 📚 6. Install Linux Kernel Headers

```bash
cd src/linux-headers
make ARCH=arm INSTALL_HDR_PATH=$PREFIX/$TARGET headers_install
cd ../..
```

---

# 🧩 7. Build glibc

```bash
mkdir -p build/glibc
cd build/glibc

../../src/glibc-2.38/configure \
  --host=$TARGET \
  --build=$(gcc -dumpmachine) \
  --prefix=$PREFIX/$TARGET \
  --with-headers=$PREFIX/$TARGET/include \
  --disable-werror

make -j"$JOBS"
make install -j"$JOBS"

cd ../..
```

---

# 🚀 8. Build Final GCC (Stage 2)

```bash
mkdir -p build/gcc-final
cd build/gcc-final

../../src/gcc-13.2.0/configure \
  --target=$TARGET \
  --prefix=$PREFIX \
  --disable-nls \
  --disable-multilib \
  --enable-languages=c,c++ \
  --with-sysroot=$PREFIX/$TARGET \
  --enable-shared \
  --enable-threads=posix \
  --enable-libatomic \
  --with-arch=armv7-a \
  --with-cpu=cortex-a7 \
  --with-fpu=vfpv4-d16 \
  --with-float=hard \
  --with-abi=aapcs-linux

make -j"$JOBS"
make install -j"$JOBS"

cd ../..
```

---

# 🧪 9. Sanity Checks

```bash
$TARGET-gcc --version
$TARGET-gcc -print-sysroot
ls $PREFIX/$TARGET/lib
ls $PREFIX/lib/gcc/$TARGET/13.2.0
```

---

# 🔗 10. Add Toolchain to PATH Permanently

```bash
echo 'export PATH="$HOME/arm-cross-toolchain/bin:$PATH"' >> ~/.bashrc
source ~/.bashrc
```

