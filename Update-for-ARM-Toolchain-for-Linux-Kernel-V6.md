
### Why
We current are using a double-forked kernel codebase (torvalds/linux-->STMicroelectronics/linux-->DatumSystems/linux) based on kernel v5.15.145.   We are updating the STMicro Linux ecosystem to from v4.1 to v6.6, primarily for security updates.   STMicro ecosystem v6.6 is based on kernel v6.6.116, and there are a sh'load of structural and code changes between STMicro linux v5 and v6.   We were using a very old Nerves toolchain v1.3.2 (based on GCC v9.2.0) which won't compile kernel v6 cleanly.   

For the purpose of using clangd, the gcc-arm-linux-gnueabihf and binutils-arm-linux-gnueabihf installed via apt install do not support all the compilation flags required by linux kernel v6.  At least for Ubuntu 22.04.5 LTS they don't.

The solution is to install a newer version of the Nerves toolchain and use that for kernel development.

### How
Download and install a newer toolchain, v13.2.0.   The older gcc-arm-linux-gnueabihf toolchain in /usr/bin/ needs to be uninstalled first.    This is complicated a bit by the fact the nerves toolchains all use Linux v5 headers.   So, the headers need to be downloaded and integrated before compiling, and we also need to make bin-utils and glibc so there is a lot to do.

Building the arm toolchain is based on instructions found at:
https://linuxvox.com/blog/building-arm-gnu-cross-compiler/


1.  Uninstall the older arm toolchain (if installed) & Install required tools (if you don't have them already)

```
sudo apt update
sudo apt install -y build-essential git wget curl texinfo bison flex gawk libgmp-dev libmpfr-dev libmpc-dev zlib1g-dev libisl-dev libncurses5-dev libc6-dev-i386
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
cd gcc-13.2.0
contrib/download_prerequisites
cd ../..

```
4.3 Kernel headers & GLIBC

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
../../src/binutils-2.40/configure --target=$TARGET --prefix=$PREFIX --enable-multilib --disable-nls --disable-werror
make -j $JOBS
make install -j $JOBS
cd ../..

```

5.2 GCC (Bootstrap)

```
mkdir -p build/gcc-bootstrap
cd build/gcc-bootstrap
../../src/gcc-13.2.0/configure --target=$TARGET --prefix=$PREFIX --enable-multilib --enable-languages=c --disable-nls --without-headers --disable-shared  --disable-threads --disable-libatomic --disable-libgomp --disable-libquadmath --disable-libssp --disable-libvtv  --disable-libstdcxx --with-arch=armv7-a --with-cpu=cortex-a7 --with-fpu=vfpv4-d16 --with-float=hard --with-abi=aapcs-linux
make -j $JOBS all-gcc
make install-gcc -j $JOBS
make all-target-libgcc -j $JOBS
make install-target-libgcc -j $JOBS
cd ../..
```

5.3 Linux Headers

```
cd src/linux-headers
make ARCH=arm INSTALL_HDR_PATH=$PREFIX/$TARGET headers_install
cd ../..
```

5.4 GLIBC

We install glibc into $PREFIX/$TARGET, which acts at the sysroot for the final GCC.
```
mkdir -p build/glibc
cd build/glibc
../../src/glibc-2.38/configure --host=$TARGET --prefix=$PREFIX/$TARGET --with-headers=$PREFIX/$TARGET/include --enable-multilib --disable-werror
make -j $JOBS
make install -j $JOBS
cd ../..
```

5.5 GCC (Final)
```
mkdir -p build/gcc-final
cd build/gcc-final
../../src/gcc-13.2.0/configure --target=$TARGET --prefix=$PREFIX --enable-multilib --enable-languages=c,c++ --disable-nls --with-glibc-version=2.38 --with-sysroot=$PREFIX/$TARGET --enable-shared --enable-threads=posix --enable-libatomic --with-arch=armv7-a --with-cpu=cortex-a7 --with-fpu=vfpv4-d16 --with-float=hard --with-abi=aapcs-linux

make -j $JOBS
make install -j $JOBS
cd ../..

```


6.  Verify install

```
$TARGET-gcc --version
$TARGET-gcc -print-sysroot
$TARGET-gcc -print-search-dirs | sed -n '1,20p'
ls $PREFIX/$TARGET/lib
ls $PREFIX/lib/gcc/$TARGET/13.2.0
```




