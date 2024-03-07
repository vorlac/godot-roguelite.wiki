You may want to reference and or use all/some of the setups included in the godot-roguelite project for your own project, the following procedure should help you achieve this cleanly.

For starters you may want to download the project for either referencing it and **generating** something similar from scratch, or **adapting** it:

"Use this template > create new repository" button on the godot-roguelite github repository
![image](https://github.com/vorlac/godot-roguelite/assets/24245302/6a14c3d9-246c-473a-bd65-90f8acfec744)

This approach will allow you to create your own cloned repository based on roguelite straight on github, you can then pull it.

Alternatively you can simply download the project as a `.zip` file, you can later adapt,

![image](https://github.com/vorlac/godot-roguelite/assets/24245302/3e00deed-bfed-4f3f-9027-292874172be3)

You can also just clone the project itself using git/version control of choice, this is usually better if you just intend to check the roguelite project and contribute to it (which isn't the focus of this article).

Creating a template and pulling it, or downloading the project `.zip` file may preserve the existing submodules located in the `/extern` folder, if so, you'll still have to [update them](https://github.com/vorlac/godot-roguelite/wiki/Updating-an-installed-setup-to-newer-godot-versions-(godot%E2%80%90roguelite-&-custom-template)) eventually though.

You can confirm if the [submodules](https://git-scm.com/book/en/v2/Git-Tools-Submodules) are preserved using `git submodule status` in the extern folder (unless you deleted it, in which case they are automatically removed). If they're not preserved, steps 3 & 4 will fix that for you further on.

*A proven efficient way to make your own project from roguelite is downloading the `.zip`, extracting it, and adapting it from there as the following steps show.*

The steps will include [generating/adapting] tags which mark how likely necesary the step is depending the approach you are taking:

1. [generating] Copy the godot-roguelite root folder setup by copying each directory and each file in from godot-roguelite root folder to your own root folder for your project.

   It is recommended that you check out the [root folder setup](https://github.com/vorlac/godot-roguelite/wiki/Folder-hierarchy-and-root-folder-key-files) since it will help you map out where everything goes in the file 
   system for the godot-roguelite project.

2. [generating/adapting] Exclude any of the following preexisting files and folders if present in your copy of roguelite, from your setup: `.github` `.out` `.vs` `.vscode` & `/extern` (this last one will automatically generate itself during steps 3 & 4)

2. [generating/adapting] Install git or some source control software that works with git (github desktop, sourcetree, fork...), make your project's root folder your own git repository using `git init` or through your source control software. The result should be an invisible `.git` file in your project's root folder.

3. [generating] Run: `git submodule add https://github.com/microsoft/vcpkg extern/vcpkg`
Or you'll get errors when CMake reaches the first lines of `vcpkg-init.cmake`. CMake doesn't create this submodule and expects you to add it manually.

4. [generating] Run: `git submodule add -b 4.2 https://github.com/godotengine/godot-cpp extern/godot-cpp`
and: `git submodule add -b 4.2 https://github.com/godotengine/godot extern/godot-engine`
Or you'll get errors when CMake reaches the submodule segments of `godot-dev-configuration.cmake`. CMake doesn't create this submodule and expects you to add it manually.
Note you can change the version for each repo.

5. [generating/adapting] Go to `/project/` and locate/add the `.gdextension` file (which should be the one that's been copied from godot-roguelite). Set it's name to the same as the one you set in step 2. Also open the file and change the name of the library for each path to your step 2 name (case sensitive).

6. [generating/adapting] Clear the contents of `src/` you are not interested in, keep in mind the original roguelite project has some nifty code in there I'd recommend checking out if you're interested in learning some basic godot API usage for C++.

7. [generating/adapting] Clear all contents in `project/`, except for the previously custom named `.gdextension` file, and start your own godot project inside this folder.

8. [generating/adapting] Open/add `vcpkg.json` and change the name entry to your own project's name. Make sure it's lowercase alphanumeric + hyphens and not reserved. (same case sensitive name as in step 3 is recommended for consistency's sake)

9. [generating/adapting] Open/add CMakeLists.txt and change "roguelite" in line 3 to your own project's name:
`set(GDEXTENSION_LIB_NAME roguelite)`
This will also be the name with which the gdextension .dll will be built.

*If you for any reason move a "roguelite based folder" after tweaking it as described in the following steps, you'll have to reconfigure the git repository in it, and submodules, as explained further on the steps. Note that the .gitmodules folder may also get messed up, but you can copy it again from [here](https://github.com/vorlac/godot-roguelite/blob/main/.gitmodules)*

*The submodules and the project itself most likely will require [updating](https://github.com/vorlac/godot-roguelite/wiki/Updating-an-installed-setup-to-newer-godot-versions-(godot%E2%80%90roguelite-&-custom-template)) further on for newer godot versions if desired.*