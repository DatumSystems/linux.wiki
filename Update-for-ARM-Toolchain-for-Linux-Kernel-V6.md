### Why
We current are using a double-forked kernel codebase (torvalds/linux-->STMicroelectronics/linux-->DatumSystems/linux) based on kernel v5.15.145.   We are updating the STMicro Linux ecosystem to from v4.1 to v6.6, primarily for security updates.   STMicro ecosystem v6.6 is based on kernel v6.6.116, and there are a sh'load of structural and code changes between STMicro linux v5 and v6.   We were using a very old Nerves toolchain v1.3.2 (based on GCC v9.2.0) which won't compile kernel v6 cleanly.   

For the purpose of using clangd, the gcc-arm-linux-gnueabihf and binutils-arm-linux-gnueabihf installed via apt install do not support all the compilation flags required by linux kernel v6.  At least for Ubuntu 22.04.5 LTS they don't.

The solution is to install a newer version of the Nerves toolchain and use that for kernel development.

### How
Download and install a newer toolchain, v13.2.0.   The older gcc-arm-linux-gnueabihf toolchain in /usr/bin/ needs to be uninstalled first.    This is complicated a bit by the fact the nerves toolchains all use Linux v5 headers.   So, the headers need to be downloaded and integrated before compiling, and we also need to make bin-utils and glibc so there is a lot to do.

Building the arm toolchain is based on instructions found at:
https://linuxvox.com/blog/building-arm-gnu-cross-compiler/

1.  Uninstall the older arm toolchain (if installed)

```
sudo apt purge -y gcc-arm-linux-gnueabihf binutils-arm-linux-gnueabihf

```

2.  Set environment for build

```
TARGET=arm-linux-gnueabihf
PREFIX=$HOME/arm-cross-toolchain
JOBS=$(nproc)
export PATH=$PREFIX/bin:$PATH

```

3.  Create directories for build

```
mkdir -p $HOME/arm-toolchain-build/{src,build}
cd $HOME/arm-toolchain-build

```

4.  Get source code

    4.1.  Binutils

```
cd src
wget https://ftp.gnu.org/gnu/binutils/binutils-2.40.tar.xz
tar xf binutils-2.40.tar.xz
cd ..

```

    4.2 GCC

```
cd src
wget https://ftp.gnu.org/gnu/gcc/gcc-13.2.0/gcc-13.2.0.tar.xz
tar xf gcc-13.2.0.tar.xz
# GCC requires prerequisites (GMP, MPFR, MPC); download them via GCC's script:
cd gcc-13.2.0
contrib/download_prerequisites
cd ../..

```

    4.3 Kernel headers

```
cd src
git clone --branch v6.6 --depth 1 https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git linux-headers
wget https://ftp.gnu.org/gnu/glibc/glibc-2.38.tar.xz
tar xf glibc-2.38.tar.xz
cd ..

```

5.  Build it all

    5.1 Binutils

```
mkdir -p build/binutils
cd build/binutils
../../src/binutils-2.40/configure \
  --target=$TARGET \
  --prefix=$PREFIX \
  --enable-multilib \          # Support multiple ARM variants (e.g., ARMv7, ARMv6)
  --disable-nls \              # Disable native language support (faster build)
  --disable-werror             # Ignore non-fatal warnings
make -j $JOBS
make install -j $JOBS
cd ../..  # Return to build root

```

    5.2 GCC/GLIBC (We need to bootstrap the build, so GCC is built twice).

```
mkdir -p build/gcc-bootstrap
cd build/gcc-bootstrap
../../src/gcc-13.2.0/configure \
  --target=$TARGET \
  --prefix=$PREFIX \
  --enable-multilib \
  --enable-languages=c,c++ \   # Build C and C++ compilers
  --disable-nls \
  --without-headers \           # No libc headers yet (bootstrap)
  --with-newlib \               # Use minimal newlib for bootstrap (temporary)
  --disable-shared              # Disable shared libraries (bootstrap)
make -j $JOBS all-gcc  # Build only GCC (not libs)
make install-gcc -j $JOBS
cd ../..
cd src/linux-headers
make ARCH=arm INSTALL_HDR_PATH=$PREFIX/$TARGET headers_install
cd ../..
mkdir -p build/glibc
cd build/glibc
../../src/glibc-2.38/configure \
  --target=$TARGET \
  --prefix=$PREFIX/$TARGET \    # Install to toolchain's target directory
  --host=$TARGET \              # Cross-compiling GLIBC itself
  --with-headers=$PREFIX/$TARGET/include \  # Linux headers path
  --enable-multilib \
  --disable-werror
make -j $JOBS
make install -j $JOBS
cd ../..
mkdir -p build/gcc-final
cd build/gcc-final
../../src/gcc-13.2.0/configure \
  --target=$TARGET \
  --prefix=$PREFIX \
  --enable-multilib \
  --enable-languages=c,c++ \
  --disable-nls \
  --with-glibc-version=2.38 \   # Match GLIBC version
  --with-sysroot=$PREFIX/$TARGET \  # Set sysroot to GLIBC install path
  --enable-shared \             # Enable shared libraries (e.g., libstdc++)
  --enable-threads=posix \      # POSIX threads support
  --enable-libatomic            # Atomic operations library
make -j $JOBS
make install -j $JOBS
cd ../..

```





