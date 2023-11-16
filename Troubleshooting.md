# Header files can't be reached (includes red underline):
## Solution 1:
	Project > Delete Cache and Reconfigure

CMake tells visual studio where to find stuff... so if the CMake intermediate files are out of date VS won't be able to make sense of things, especially if things changed a lot since the last time your ran the configuration/build

## Solution 2:
Close and open Visual Studio. (yeah sometimes it takes just that)

# Running the built godot-roguelite game shows godot logo and then crashes with error
Error:
```
ERROR: validation check failed => condition: (file_access_success) at: rl::utils::resource::preload::scene<class rl::Level,class godot::PackedScene>::scene (C:\Users\dylan\Desktop\LocalRepos\godot-roguelite\src\util/scene.hpp:90)
```

Solution:
	`src/util/scene.hpp`
remove/comment line 88 to line 93

# Cannot read .dll error when VS Building
Pre Godot 4.2 The godot project needs to be closed in order for the dll library to be built.
It's also noteworthy to mention that you don't need to have the editor open at all in order to [build and test your game after changing the code](https://github.com/vorlac/godot-roguelite/wiki/Debugging-on-Visual-Studio-Community).

# Proposed CMake Script Changes + Editor lag when adding classes through Visual Studio Community
With the CMake addon installed, you may have the `Tools > Options > CMake, “Enable automatic CMake script modification` toggle on (it's on by default).
This can cause editor lag when adding new classes through the VS Community editor, and also proposes changes to the cmake files (which you most likely won't want).

Toggle the automatic CMake script modification off to avoid issues with this.

![image](https://github.com/vorlac/godot-roguelite/assets/24245302/a642c821-44df-468c-b49d-e4939be1c901)
![image](https://github.com/vorlac/godot-roguelite/assets/24245302/78ca61d6-896a-4373-b16e-1b33857f7e02)
