# Using vcpkg

vcpkg who's dependencies and installation are all completely managed by the [CMake setup](https://github.com/vorlac/godot-roguelite/wiki/CMake-%E2%80%90-system-layout-setup), allows us to run `find_package()` from `CMakeLists.txt`, which finds and defines external libraries thanks to it's library ports list.

Once we find and define a library through vcpkg in CMake, we then include it in `target_link_libraries` by pointing to it's declaration.

Important: Libraries also must be defined by their name in [vcpkg.json](https://github.com/vorlac/godot-roguelite/blob/main/vcpkg.json)'s "dependencies" entry. Check the libraries supported by vcpkg [here](https://vcpkg.link/browse/all).
## Relevant vcpkg CMakeLists.txt lines:

Run the vcpkg initializer:
```include(vcpkg-init)```

Install vcpkg dependencies:
```include(vcpkg-install-deps)```

2 default 3rd party libraries are linked for godot-roguelite:

[Find 3rd party libs with vcpkg](https://github.com/vorlac/godot-roguelite/blob/eb2c8edf247c8ad7082933c1427f8559f47cfbcd/CMakeLists.txt#L172):
```find_package(fmt CONFIG REQUIRED)```
```find_package(spdlog CONFIG REQUIRED)```

[Link libraries](https://github.com/vorlac/godot-roguelite/blob/eb2c8edf247c8ad7082933c1427f8559f47cfbcd/CMakeLists.txt#L299):
```
target_link_libraries(${PROJECT_NAME}
    PUBLIC godot::cpp
    PRIVATE fmt::fmt
    PRIVATE fmt::fmt-header-only
    PRIVATE spdlog::spdlog_header_only
```

**PUBLIC:** Would mean that other targets could access functionality from those libraries as well.

**PRIVATE:** Means just it's scoped to that binary and nothing else

If you're only building one thing and there aren't libraries that could depend on others mixed in you can tend to just make everything private.
## IDENTIFIERS:
`godot::cpp` [CMakeLists.txt]([https://github.com/godotengine/godot-cpp/blob/0a6a19e33bb75d9f6f23adf16b4e695d009b0fc6/CMakeLists.txt#L142](https://github.com/godotengine/godot-cpp/blob/0a6a19e33bb75d9f6f23adf16b4e695d009b0fc6/CMakeLists.txt#L142 "https://github.com/godotengine/godot-cpp/blob/0a6a19e33bb75d9f6f23adf16b4e695d009b0fc6/CMakeLists.txt#L142"))
`fmt::fmt` [Usage](https://fmt.dev/latest/usage.html#usage-with-cmake) [CMakeLists.txt](https://github.com/fmtlib/fmt/blob/6b0082e6c799c42c41596c008b2891fb6b786143/CMakeLists.txt#L288C3-L288C3)
`fmt::fmt-header-only` [Usage](https://fmt.dev/latest/usage.html#usage-with-cmake) [CMakeLists.txt](https://github.com/fmtlib/fmt/blob/6b0082e6c799c42c41596c008b2891fb6b786143/CMakeLists.txt#L340)
`spdlog::spdlog_header_only` [CMakeLists.txt](https://github.com/gabime/spdlog/blob/ac55e60488032b9acde8940a5de099541c4515da/CMakeLists.txt#L199)

are all identifiers which are specified in each project's `CMakeLists.txt`.

Alternatively you can also find out the library identifiers by reading the CMake process output when opening the VS project after having added the library names to `vcpkg.json`, which displays some linking instructions for CMakeLists.txt, including the identifiers.
# Libraries not included in the vcpkg ports list
*Libraries that use CMake but aren't registered with vcpkg, and libraries that don't use CMake build system at all are trickier, so THIS SECTION IS A WIP, yet here's some ideas:*

Firstly, see if the library you are trying to link has a guide on how to add it to your project, some libraries even provide information on how to link them using CMake (for example on their github page if existing).

If the library also uses CMake as it's own build system, you can try adding it as a submodule. This approach would involve:
1. Running the following command. If you want to keep things tidy, point to the roguelite `extern` folder as location for it:

   ```git submodule add <repo url> extern/libraryname``` 
   
   If you want a specific branch from the library run:

   ```git submodule add -b <branch name> <repo url> extern/libraryname```
   
   note that the path is relative for this example so you should run this command from the root path for your project).
2. Run the following command for initializing the submodule and fetching the repo code to populate the directory: 

   ```git submodule update --init --recursive```

3. Add 

   ```add_subdirectory(${CMAKE_CURRENT_SOURCE_DIR}/extern/libraryname)``` 
   
   in your `CMakeLists.txt`
4. Like with the vcpkg approach, don't forget to add the library with `target_link_libraries`
# Further notes
The godot-roguelite CMake setup for linking 3rd party libraries also enforces static linking whenever possible with vcpkg thanks to [vcpkg-init.cmake](https://github.com/vorlac/godot-roguelite/blob/4819affee22fd6bc5e5cc3557ad3a9f62b9f3263/cmake/vcpkg-init.cmake#L13)