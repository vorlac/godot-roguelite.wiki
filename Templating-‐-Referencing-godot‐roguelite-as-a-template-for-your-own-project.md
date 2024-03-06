[Dependency installation](https://github.com/vorlac/godot-roguelite/wiki/Windows-10-%E2%80%90-How-to-install-all-of-the-required-dependencies) is required for both the default roguelite and a templated setup to work.

You may want to reference and or use all/some of the setups included in the godot-roguelite project for your own project.

There are two recommended approaches for this:
# "Use this template > create new repository" button on the godot-roguelite github repository approach
![image](https://github.com/vorlac/godot-roguelite/assets/24245302/6a14c3d9-246c-473a-bd65-90f8acfec744)

This approach will allow you to create your own cloned repository based on roguelite, you can then pull and manage using git (or github desktop, 
sourcetree, fork... whatever your source control software of choice may be).

Doing this may preserve the existing submodules located in the `/extern` folder, you'll still have to [update them](https://github.com/vorlac/godot-roguelite/wiki/Updating-an-installed-setup-to-newer-godot-versions-(godot%E2%80%90roguelite-&-custom-template)) eventually though.

Then you can follow steps 2, 3, 6, 7 & 8 from the following manual copy guide to adapt it into your own project.
# Manually copy or generate each component into your own project approach (recommended)
This approach envolves taking a look at this repository, looking at downloaded zip contents from this repo, or looking at a cloned repository from roguelite (from the previous approach), to build our own project while changing some key elements from roguelite. For only adapting a cloned repository ignore steps 1, 4 & 5.

1. Copy the godot-roguelite root folder setup by copying each directory and each file in from godot-roguelite root folder to your own root folder (you'd likely want to also consider making your folder a git repository).

   It is recommended that you get to understand a bare minimum on what each file is doing and how it actually works, and also what each directory is for, 
   so you can take this step as an opportunity to learn what each part does.

   Check out the [root folder setup](https://github.com/vorlac/godot-roguelite/wiki/Folder-hierarchy-and-root-folder-key-files) since it contains the 
   most essential distribution of elements for the godot-roguelite gdextension project approach and what they are for.

2. Open CMakeLists.txt and change "roguelite" in line 3 to your own project's name:
`set(GDEXTENSION_LIB_NAME roguelite)`
This will also be the name with which the gdextension .dll will be built.

3. Open `vcpkg.json` and change the name entry to your own project's name. Make sure it's lowercase alphanumeric + hyphens and not reserved. (same case sensitive name as in step 2 is recommended for consistency's sake)

4. Run: `git submodule add https://github.com/microsoft/vcpkg extern/vcpkg`
Or you'll get errors when CMake reaches the first lines of `vcpkg-init.cmake`. CMake doesn't create this submodule and expects you to add it manually.

5. Run: `git submodule add -b 4.2 https://github.com/godotengine/godot-cpp extern/godot-cpp`
and: `git submodule add -b 4.2 https://github.com/godotengine/godot extern/godot-engine`
Or you'll get errors when CMake reaches the submodule segments of `godot-dev-configuration.cmake`. CMake doesn't create this submodule and expects you to add it manually.
Note you can change the version for each repo.

6. Go to `/project/` and locate the `.gdextension` file (which should be the one that's been copied from godot-roguelite). Change it's name to the same as the one you set in step 2. Also open the file and change the name of the library for each path to your step 2 name (case sensitive).

7. Clear the contents of `src/` you are not interested in, keep in mind the original roguelite project has some nifty code in there I'd recommend checking out if you're interested in learning some basic godot API usage for C++.

8. Clear all contents in `project/`, except for the previously custom named `.gdextension` file, and start your own godot project inside this folder.

Note: the submodules and the project itself most likely will require [updating](https://github.com/vorlac/godot-roguelite/wiki/Updating-an-installed-setup-to-newer-godot-versions-(godot%E2%80%90roguelite-&-custom-template)) further on for newer godot versions if desired.