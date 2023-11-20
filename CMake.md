Notes based on:
https://github.com/vorlac/godot-roguelite/wiki#cmake-configuration

# About CMake in godot-roguelite:
godot-roguelite project has heavy use of CMake for:
- Submodule initializations: `extern/godot-engine`, `extern/godot-cpp`, and `extern/vcpkg`
- Configuring vcpkg for quick use of 3rd dependencies for CMake.
- Building the godot engine for better debugging. Better VS intellisense.
- Build 3rd party libraries necessary for the gdextension.
- Enforce static linking if possible.
- Building the gdextension.

The key part of the whole CMake system is a script called `CMakeLists.txt` in godot-roguelite's root folder.

This script (includes various other `.cmake` scripts for specific functions) configures our gdextension .dll build that will be constructed when running Build (CNTRL+B) from Visual Studio Community.

# Visual Studio Community:
The CMake configuration may run automatically right when we open the project from Visual Studio Community (as folder).

We can also force it to run with `Project > Delete Cache and Reconfigure`. It will also re-run if we edit any of the cmake related scripts.

**CMake tools add-on** is required for this to work, and the .vs (visual studio project) needs to also be in the same root folder as `CMakeLists.txt`