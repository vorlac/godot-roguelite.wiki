In depth notes based on:
https://github.com/vorlac/godot-roguelite/wiki/#install-dependencies

# godot-roguelite dependencies:

- GCC & GDB: GCC installation command `sudo dnf install gcc gcc-c++` will likely include both, else also run `sudo dnf install gdb`
- LLVM & LLDB & Clang: `sudo dnf install llvm llvm-devel lldb lldb-devel clang clang-devel`
- Cmake: `sudo dnf install cmake` for just the core system and commands (required), `sudo dnf install cmake-gui` if you also want to try out the GUI for some reason.
- VCPKG: `sudo dnf install vcpkg`
- Python: is already installed on Fedora and likely unnecessary to get roguelite working.
- SCons: Just use `sudo dnf install scons`
- Ninja: `sudo dnf install ninja-build`

You may also require installing a c++ runtime library for godot engine to build properly (this will happen on first CMake run):
`sudo dnf install -y libstdc++-static`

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