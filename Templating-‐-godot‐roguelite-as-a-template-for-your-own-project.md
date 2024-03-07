You may want to reference and or use all/some of the setups included in the godot-roguelite project for your own project, the following procedure should help you achieve this cleanly.

For starters you may want to download the project for either referencing it and **generating** something similar from scratch, or **adapting** it:

"Use this template > create new repository" button on the godot-roguelite github repository
![image](https://github.com/vorlac/godot-roguelite/assets/24245302/6a14c3d9-246c-473a-bd65-90f8acfec744)

This approach will allow you to create your own cloned repository based on roguelite straight on github, you can then pull it.

Alternatively you can simply download the project as a `.zip` file, you can later adapt,

![image](https://github.com/vorlac/godot-roguelite/assets/24245302/3e00deed-bfed-4f3f-9027-292874172be3)

You can also just clone the project itself using git/your version control software of choice, this is usually better if you just intend to check the roguelite project and contribute to it (which isn't the focus of this article).

*A proven efficient way to make your own project from roguelite is downloading the `.zip`, extracting it right where you want it, and adapting it from there as the following steps show.*

1. Follow the godot-roguelite root folder setup by having each directory and each file in from godot-roguelite root folder in your own root folder for your project.

   It is recommended that you check out the [root folder setup](https://github.com/vorlac/godot-roguelite/wiki/Folder-hierarchy-and-root-folder-key-files) since it will help you map out where everything goes in the file 
   system for the godot-roguelite project layout.

2. Exclude any of the following preexisting files and folders if present in your copy of roguelite, from your setup: `.github`, `.out` & `extern/` (this last one will regenerate naturally if you setup the submodules correctly in step 3 & 4).

2. Install git or some source control software that works with git (github desktop, sourcetree, fork...), make your project's root folder your own git repository using `git init` or through your source control software. The result should be a hidden `.git` file in your project's root folder.

3. Make sure you have the vcpkg submodule set up, 
   
   If you've created a template and pulled it, or downloaded the project `.zip` file the roguelite submodules may have been preserved.

   You can confirm any existing [submodules](https://git-scm.com/book/en/v2/Git-Tools-Submodules) using `git submodule status`. If no submodules are 
   setup, run the command in this step and step 4:

   run: `git submodule add https://github.com/microsoft/vcpkg extern/vcpkg`

4. Make sure you have the godot-cpp and godot submodules set up,

   run: `git submodule add -b 4.2 https://github.com/godotengine/godot-cpp extern/godot-cpp`
   
   and: `git submodule add -b 4.2 https://github.com/godotengine/godot extern/godot-engine`

   Note: you can change the version for each repo.

5. In a `project/` folder locate/add the `.gdextension` file (which should be the one that's been copied from godot-roguelite). Set it's name to your project's name, you might want to consider that name being the same as in the following following steps for consistency's sake. Also open the file and change the name of the library for each path to that same name (case sensitive).

7. Clear all contents in `project/`, except for the previously custom named `.gdextension` file, and start your own godot project inside this folder.

6. In a `src/` folder, add/preserve any source code you're interested in initially, the original roguelite project has some good code that is recommended for checking out if you're interested in learning some basic godot API usage for C++. You can later open the `src/` folder from your IDE.

8. Open/add `vcpkg.json` and change the name entry to your own project's name. Make sure it's lowercase alphanumeric + hyphens and not reserved. (same case sensitive name as in step 3 is recommended for consistency's sake)

9. Open/add CMakeLists.txt and change "roguelite" in line 3 to your own project's name:
`set(GDEXTENSION_LIB_NAME roguelite)`
This will also be the name with which the gdextension .dll will be built.

*If you for any reason move a "roguelite based folder" after tweaking it as described in the previous steps, you may have to review the steps in order for the project to work properly.*

*The submodules and the project itself most likely will require [updating](https://github.com/vorlac/godot-roguelite/wiki/Updating-an-installed-setup-to-newer-godot-versions-(godot%E2%80%90roguelite-&-custom-template)) further on for newer godot versions if desired.*