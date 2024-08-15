You may want to reference and or use all/some of the setups included in the godot-roguelite project for your own project, the following procedure should help you achieve this cleanly.

For starters you may want to download the project for either referencing it and **generating** something similar from scratch, or **adapting** it:

"Use this template > create new repository" button on the godot-roguelite github repository
![image](https://github.com/vorlac/godot-roguelite/assets/24245302/6a14c3d9-246c-473a-bd65-90f8acfec744)

This approach will allow you to create your own cloned repository based on roguelite straight on github, you can then pull it.

Alternatively you can simply download the project as a `.zip` file, you can later adapt,

![image](https://github.com/vorlac/godot-roguelite/assets/24245302/3e00deed-bfed-4f3f-9027-292874172be3)

You can also just clone the project itself using git/your version control software of choice, and adapt it, contribute to it, or make a local copy of it and work from there.

*The installation and use of Git Bash is recommended for quickly running git commands from a directory without having to run commands relatively or move to the adequate directory manually with the standard command prompt.*

1. Follow the godot-roguelite root folder setup by having each directory and each file in from godot-roguelite root folder in your own root folder for your project.

   It is recommended that you check out the [root folder setup](https://github.com/vorlac/godot-roguelite/wiki/Folder-hierarchy-and-root-folder-key-files) since it will help you map out where everything goes in the file 
   system for the godot-roguelite project layout.

2. Exclude any of the following preexisting files and folders if present in your copy of roguelite, from your setup: (hidden)`.git`, `.github`, `.out` & `extern/`, this last one will regenerate naturally by completing the submodule steps correctly.

3. Remove `.gitmodules` file contents.

4. Install git or some source control software that works with git (github desktop, sourcetree, fork...), make your project's root folder your own git repository using `git init` or through your source control software. The result should be a hidden `.git` file in your project's root folder.

5. Remove preexisting submodules since they may be messed up at this point, let's start by doing this to reconfigure them from scratch.

   From any folder in your repo run: `git rm --cached extern/vcpkg -r`

   and: `git rm --cached extern/godot -r`

   and: `git rm --cached extern/godot-cpp -r`

6. Go to `.git\modules\extern` and remove all folders within this folder. Then open `.git\config` file and remove submodule entries there.

7. Make sure you have the vcpkg submodule set up, to do this: 
   
   If you've created a template and pulled it, or downloaded the project `.zip` file the roguelite submodules may have been preserved.

   You can confirm any existing [submodules](https://git-scm.com/book/en/v2/Git-Tools-Submodules) using `git submodule status`. If no submodules are 
   setup, run the command in this step and step 4:

   From any folder in your repo run: `git submodule add https://github.com/microsoft/vcpkg extern/vcpkg`

8. Make sure you have the godot-cpp and godot submodules set up, to do this: 

   From any folder in your repo run: `git submodule add -b <your project's godot version here> https://github.com/godotengine/godot-cpp extern/godot-cpp`
   
   and: `git submodule add -b <your project's godot version here> https://github.com/godotengine/godot extern/godot-engine`

   Note: you can change the version for each repo.

9. Make sure your `.gitmodules` file only has the 3 entries for your 3 previously added submodules (for ease you can just assert the contents of the file are the same as [here](https://github.com/vorlac/godot-roguelite/blob/main/.gitmodules))

10. Write down an internal name to use in various parts of your project's setup, make sure it's lowercase alphanumeric + hyphens and not reserved by vcpkg, this will avoid issues (specially with vcpkg) further down the line.

11. In `project/` folder locate/add the `.gdextension` file (which should be the one that's been copied from godot-roguelite). Set it's name step 5 name. Also open the file and change the name of the library for each path to step 5 name.

12. Clear all contents in `project/`, except for the previously custom named `.gdextension` file, and start your own godot project inside this folder.

13. In `src/` folder, add/preserve any source code you're interested in initially, the original roguelite project has some good code that is recommended for checking out if you're interested in learning some basic godot API usage for C++. You can later open the `src/` folder from your IDE.

14. Open/add `vcpkg.json` and change the name entry to step 5 name.

15. Open/add CMakeLists.txt and change "roguelite" in line 3 to step 5 name:
`set(GDEXTENSION_LIB_NAME roguelite)`
This will also be the name with which the gdextension .dll will be built.

After completing these steps you can proceed with checking if your IDE can properly open your source and reach godot's classes (if u'r using VS Community, opening from folder is suggested versus creating a project). Check out other tutorials in this wiki for further steps.

*Moving "roguelite based setup" can cause the project to stop working. It's likely classes would then stop being reachable, if so, it's quite likely you'll have to review the previous steps (specially submodule setup) or start from scratch.*

*Luckily you can easily move/copy around your `/src` and `/project` contents to any new setup.*

*The submodules and the project itself most likely will require [updating](https://github.com/vorlac/godot-roguelite/wiki/Updating-an-installed-setup-to-newer-godot-versions-(godot%E2%80%90roguelite-&-custom-template)) further on for newer godot versions if desired.*