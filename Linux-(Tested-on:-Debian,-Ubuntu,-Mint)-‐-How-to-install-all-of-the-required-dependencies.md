In depth notes based on:
https://github.com/vorlac/godot-roguelite/wiki/#install-dependencies

# godot-roguelite dependencies:

- GCC & GDB: Can be installed through App Center - Software Manager. First GCC result may include both.
- LLVM & LLDB: Can be installed through App Center - Software Manager. First LLVM-AIO result includes both, if not found, install each separately.
- Clang: `sudo apt install clang`
- Cmake: Can be installed through App Center - Software Manager. First CMake result.
- VCPKG: `sudo apt install vcpkg` 
    seems to have a curl dependency it can't find on Ubuntu: `sudo apt-get install curl zip unzip tar`
- Python: is already installed on many Linux distros and likely unnecessary to get roguelite working.
- SCons: If you're having trouble to install pip just to install scons, just use `sudo apt install scons`
- Ninja: `sudo apt install ninja-build`

# Dependencies for opening this project in Visual Studio Code

Install visual studio code.
You will probably be automatically prompted to install the following extensions, if so, click accept, else you'll have to find the following ones:

- MSVC C++ (C/C++ extension)
- C++ CMake tools for windows
- Clang build tools

# First CMake run on Visual Studio
Once you are done with all of the dependencies:

Open Godot-Roguelite with Visual Studio Code as a folder.
The CMake script included in the project may run automatically, wait until it finishes or run it manually (`Shift + Alt + P`: Then search for CMake: Delete cache and reconfigure.).

Then you can run your first gdextension .dll build: `Shift + Alt + B`: CMake build.