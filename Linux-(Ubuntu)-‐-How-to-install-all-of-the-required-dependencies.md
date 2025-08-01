Notes based on:
https://github.com/vorlac/godot-roguelite/wiki/#install-dependencies

# godot-roguelite dependencies:

- GCC & GDB: Can be installed through App Center. First GCC result includes both.
- LLVM & LLDB: Can be installed through App Center. First LLVM-AIO result includes both.
- Clang: Can be installed through App Center. First Clang result.
- Cmake: Can be installed through App Center. First CMake result.
- VCPKG seems to have a curl dependency it can't find on Ubuntu:
       sudo apt-get install curl zip unzip tar
- Python: is already installed on Ubuntu and likely unnecessary to get roguelite working.
- SCons: If you're having trouble to install pip just to install scons, just use `sudo apt install scons`
- Ninja: `sudo apt install ninja-build`