# 🛠️ Building an STM32MP157 ARM Cross‑Compiler Toolchain  
**GCC 13.2.0 · glibc 2.38 · Linux Headers 6.6 · Binutils 2.40**

## Why
When working on the kernel, using VSCode with clangd will flag syntax and other compiler errors automatically.   This requires a compile_commands.json file be created by building the kernel outside of buildroot.   So the cross-compiler that is used by Nerves (Buildroot) is needed on the local computer.  This page describes how to download, compile, and install said cross-compiler.

## Overview
We are upgrading our Linux ecosystem from **STMicro v4.1 → v6.6**, which requires a modern cross‑compiler capable of building Linux kernel 6.x and associated userland. The existing Nerves toolchain (GCC 9.2.0) and Ubuntu’s packaged `gcc-arm-linux-gnueabihf` are too old and lack support for required kernel build flags.   We will install the toolchain locally for use with clangd while doing kernel modifications.

This document describes how to build a modern, optimized **ARM hard‑float (arm-linux-gnueabihf)** toolchain tuned specifically for the **STM32MP157 (Cortex‑A7)**.   You can cut and paste each step separately, or there is a bash script attached that will do the entire process, except for _**Install Dependencies & Remove Old Toolchains**_ below.  Building the arm toolchain is based on instructions found at: https://linuxvox.com/blog/building-arm-gnu-cross-compiler/.

Bash script for install:
[arm-cross-compiler-v13.2.0-install.sh](https://github.com/user-attachments/files/25428682/arm-cross-compiler-v13.2.0-install.sh)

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

# 📦 Install Dependencies & Remove Old Toolchains

```bash
sudo apt update
sudo apt install -y \
  build-essential git wget curl texinfo bison flex gawk \
  libgmp-dev libmpfr-dev libmpc-dev zlib1g-dev libisl-dev \
  libncurses5-dev libc6-dev-i386

sudo apt purge -y gcc-arm-linux-gnueabihf binutils-arm-linux-gnueabihf || true
```

---

# 🌍 1. Environment Setup
```
TARGET=arm-linux-gnueabihf
PREFIX="$HOME/arm-cross-toolchain"
SYSROOT="$PREFIX/$TARGET"
JOBS=$(nproc)

export PATH="$PREFIX/bin:$PATH"

TOP="$HOME/arm-toolchain-build"
SRC="$TOP/src"
BLD="$TOP/build"

mkdir -p "$SRC" "$BLD"
cd "$TOP"
```

---

# 📥 2. Download Sources

### Binutils
```bash
cd "$SRC"
wget -c https://ftp.gnu.org/gnu/binutils/binutils-2.40.tar.xz
tar xf binutils-2.40.tar.xz
```

### GCC
```bash
wget -c https://ftp.gnu.org/gnu/gcc/gcc-13.2.0/gcc-13.2.0.tar.xz
tar xf gcc-13.2.0.tar.xz
( cd gcc-13.2.0 && ./contrib/download_prerequisites )
```

### Linux Headers & glibc
```bash
git clone --branch v6.6 --depth 1 \
  https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git \
  linux-headers || true

wget -c https://ftp.gnu.org/gnu/glibc/glibc-2.38.tar.xz
tar xf glibc-2.38.tar.xz
cd "$TOP"
```

---

# 🔧 3. Build Binutils (with sysroot)
```bash
mkdir -p "$BLD/binutils"
cd "$BLD/binutils"

"$SRC/binutils-2.40/configure" \
  --target="$TARGET" \
  --prefix="$PREFIX" \
  --with-sysroot="$SYSROOT" \
  --disable-nls \
  --disable-werror \
  --disable-multilib

make -j"$JOBS"
make install -j"$JOBS"

cd "$TOP"
```
---

# 📚 4. Install Linux Kernel Headers → $SYSROOT/usr/include
```bash
cd "$SRC/linux-headers"

make mrproper
make ARCH=arm INSTALL_HDR_PATH="$SYSROOT/usr" headers_install

cd "$TOP"

```

---

# 🏗️ 5. Bootstrap GCC (Stage 1) no glibc
```bash
mkdir -p "$BLD/gcc-stage1"
cd "$BLD/gcc-stage1"

"$SRC/gcc-13.2.0/configure" \
  --target="$TARGET" \
  --prefix="$PREFIX" \
  --with-sysroot="$SYSROOT" \
  --with-build-sysroot="$SYSROOT" \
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
  --with-cpu=cortex-a7 \
  --with-fpu=vfpv4-d16 \
  --with-float=hard \
  --with-abi=aapcs-linux

make -j"$JOBS" all-gcc
make install-gcc -j"$JOBS"

cd "$TOP"
```

---

# 🧩 6. glibc headers + startfiles (crt*.o)
```bash
mkdir -p "$BLD/glibc"
cd "$BLD/glibc"

CC="$TARGET-gcc" \
CXX="$TARGET-g++" \
AR="$TARGET-ar" \
RANLIB="$TARGET-ranlib" \
"$SRC/glibc-2.38/configure" \
  --host="$TARGET" \
  --build="$(gcc -dumpmachine)" \
  --prefix=/usr \
  --with-headers="$SYSROOT/usr/include" \
  --disable-werror

### headers
make install-headers install_root="$SYSROOT"
touch "$SYSROOT/usr/include/gnu/stubs.h"

### make GCC's expected include dir point at real headers
mkdir -p "$SYSROOT"
cd "$SYSROOT"
rm -rf include
ln -s usr/include include
cd "$BLD/glibc"

### crt startfiles
make csu/subdir_lib -j"$JOBS"
mkdir -p "$SYSROOT/usr/lib"
install csu/crt1.o csu/crti.o csu/crtn.o "$SYSROOT/usr/lib"

cd "$TOP"

```

---

# 🚀 7. libgcc (stage2, now that crt*.o exist)
```bash
cd "$BLD/gcc-stage1"

make all-target-libgcc -j1
make install-target-libgcc -j"$JOBS"

cd "$TOP"
```

---

# 🧪 8. full glibc (into sysroot)
```bash
cd "$BLD/glibc"

# full glibc; install_root puts it under $SYSROOT/{lib,usr/lib,...}
make -j"$JOBS"
make install install_root="$SYSROOT" -j"$JOBS"

cd "$TOP"
```

---

# 🔗 9.  GCC final (stage3, full C/C++)
```bash
mkdir -p "$BLD/gcc-final"
cd "$BLD/gcc-final"

# ensure target links see sysroot (build-sysroot) and avoid extra libs
LDFLAGS_FOR_TARGET="--sysroot=$SYSROOT -Wl,-rpath-link,$SYSROOT/usr/lib -Wl,-rpath-link,$SYSROOT/lib" \
CFLAGS_FOR_TARGET="--sysroot=$SYSROOT" \
"$SRC/gcc-13.2.0/configure" \
  --target="$TARGET" \
  --prefix="$PREFIX" \
  --with-sysroot="$SYSROOT" \
  --with-build-sysroot="$SYSROOT" \
  --disable-nls \
  --disable-multilib \
  --enable-languages=c,c++ \
  --enable-shared \
  --enable-threads=posix \
  --disable-libssp \
  --disable-libquadmath \
  --disable-libgomp \
  --disable-libvtv \
  --disable-libsanitizer \
  --with-cpu=cortex-a7 \
  --with-fpu=vfpv4-d16 \
  --with-float=hard \
  --with-abi=aapcs-linux

make -j"$JOBS"
make install -j"$JOBS"

cd "$TOP"
```

---

# 🚀 10.  Sanity Check
```bash
"$TARGET-gcc" --version
"$TARGET-gcc" -print-sysroot
echo "== sysroot layout =="
ls -R "$SYSROOT/lib" "$SYSROOT/usr/lib" "$PREFIX/lib/gcc/$TARGET" || true
```

---

# 🔧 11.  Add toolchain to path in ~/.bashrc
```bash
BASHRC="$HOME/.bashrc"
TOOLCHAIN_PATH="$PREFIX/bin"

### Only add the PATH line if it isn't already present
if ! grep -q "$TOOLCHAIN_PATH" "$BASHRC"; then
  echo "" >> "$BASHRC"
  echo "# Added by ARM cross-toolchain build script" >> "$BASHRC"
  echo "export PATH=\"$TOOLCHAIN_PATH:\$PATH\"" >> "$BASHRC"
  echo "Toolchain path added to ~/.bashrc"
else
  echo "Toolchain path already present in ~/.bashrc"
fi
```





