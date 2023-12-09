# Header files can't be reached (includes red underline):
Symptoms may include intellisense failing to detect classes and/or plainly unreachable classes (noticed in errors when building).
This issue may occur while creating a [custom templated project](https://github.com/vorlac/godot-roguelite/wiki/Templating-%E2%80%90-Referencing-godot%E2%80%90roguelite-as-a-template-for-your-own-project) or just moving/messing around with the original godot-roguelite repo.

## Solution 1:
`Project > Delete Cache and Reconfigure`

## Solution 2:
Building may not fail even if your intellisense does, and it may actually fix your intellisense issue (if that's your only issue).
`Build > Build gdextension`

## Solution 3:
Close and open Visual Studio. (yeah sometimes it takes just that)

## Solution 4:
1. Close the project in vs.
2. Delete `.out` folder
3. In vs let cmake run when the vs project opens or hit `delete cache and reconfigure`.
4. Make sure the `.out` folder regenerates. If it doesn't after 30s, edit CMakeLists.txt (eg: add a space, remove and save). That should get the .out file back.
5. Run a gdextension build.
6. After the build finishes, wait a while and see if intellisense recovers.

## Solution 5:
`Project > Rescan Solution`

## Solution 6:
Change the debugger back and forth and let VS rest for a while each change.

![image](https://github.com/vorlac/godot-roguelite/assets/24245302/37f21cb3-d994-442f-a3c5-bad6939ef785)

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
It's also noteworthy to mention that you don't need to have the editor open at all in order to [build and test your game after changing the code](https://github.com/vorlac/godot-roguelite/wiki/Visual-Studio-Community-%E2%80%90-Running-and-debugging).

# Proposed CMake Script Changes + Editor lag when adding classes through Visual Studio Community
With the CMake addon installed, you may have the `Tools > Options > CMake, “Enable automatic CMake script modification` toggle on (it's on by default).
This can cause editor lag when adding new classes through the VS Community editor, and also proposes changes to the cmake files (which you most likely won't want).

Toggle the automatic CMake script modification off to avoid issues with this.

![image](https://github.com/vorlac/godot-roguelite/assets/24245302/308ea699-9251-4ada-b9e1-327863288007)