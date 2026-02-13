### Why
Usually, the Datum kernel fork is compiled using buildroot or Nerves, which is based on buildroot.   However, when working on the kernel it is nice to have the VSCode clangd plugin working to show compiler errors, cross references, etc.   The clangd server works like ElixirLS, it will show compiler errors and warnings from withing VSCode, so you won't have to compile in a different console window then look up the line numbers for editing in VSCode.   In order to setup clangd for a project like the Linux kernel, you need to be able to compile to generate a compile_commands.json file that is used by clangd.

### Steps to compile
1. Update the Ubuntu package index
1. Install the ARM cross-compiler and utilities
1. Install other dependencies and utilities
1. Configure the kernel
1. Compile the kernel

Commands for steps 1-3
```
sudo apt update
sudo apt install -y gcc-arm-linux-gnueabihf arm-linux-gnueabihf-cpp binutils-arm-linux-gnueabihf bison flex lzop
```

Command for steps 4&5:
```
cp linux.config .config                                   # Use the linux.config from the nerves_system_brick project.
make ARCH=arm menuconfig                                  # After the config utility opens, save the configuration using the menus.  This will overwrite the .config file.
cp .config linux.config                                   # We will store the config is the repository.
make ARCH=arm CROSS_COMPILE=arm-linux-gnueabihf- all      # Build the kernel
```

See the wiki page "How To Setup clangd" to configure clangd.