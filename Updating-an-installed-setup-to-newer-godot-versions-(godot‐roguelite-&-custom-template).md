Eventually it may occur that godot updates, (roguelite should soon after, but if it doesn't, check the branches, there may already be an unmerged version for your newer godot version, or you can PR an update yourself with the following instructions). 

In such cases you will have to update your local copy of `godot-roguelite` (if you pulled commits that update the godot version) or custom [templated setup](https://github.com/vorlac/godot-roguelite/wiki/Templating-%E2%80%90-godot%E2%80%90roguelite-as-a-template-for-your-own-project). 

This procedure should allow you to cleanly stay up to date on your side (pulling the new godot-roguelite commits alone may be insufficient to get your setup fully working properly on a newer godot version):

1. Open `.gitmodules` and change/make sure that the `godot-cpp` & `godot-engine` `branch` versions point to the new godot version.
2. Go to the `extern\godot-engine` and `extern\godot-cpp` module url paths, which should be where their submodules where generated, and run for each directory (you can use gitbash to run git commands in each directory or just change directory in a console): 
	1. `git checkout master`
	2. `git pull`
	3. `git checkout <NewBranchForVersionNumber>` eg: `git checkout 4.4`
	4. `git pull`
3. Update compatibility-minimum to the new godot version in `.gdextension`
5. Remove all contents in `extern\godot-engine\bin`, make sure they regenerate after step 5 since you need the compiled engine in that folder to be updated if you wish to continue opening it in debug mode from editor straight from visual studio (thanks to `\.vs\launch.vs.json`).
5. In visual studio community: `Project > Delete cache and reconfigure`, for visual studio code `Cntrl + Alt + P` then `CMake: Delete cache and reconfigure`
6. In visual studio community: `Build > Build gdextension`, for visual studio code `Cntrl + Alt + B` then `CMake: Build`
7. Open the godot project once with the new godot engine editor. You can do this manually opening godot or just running the visual studio community debugger in (editor) mode.