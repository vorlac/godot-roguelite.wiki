Eventually it may occur that godot updates, and you may wish to also update either your local copy of godot-roguelite (you can either submit a PR updating the actual project or wait for an update) or your own [templated setup](https://github.com/vorlac/godot-roguelite/wiki/Templating-%E2%80%90-Referencing-godot%E2%80%90roguelite-as-a-template-for-your-own-project). This procedure should allow you to cleanly stay up to date, and performing it is likely to be required on your side, even in godot-roguelite's case where the project will likely be updated in remote (pulling the new commits alone may be insufficient to get your setup fully working on a newer godot version):

1. Open `.gitmodules` and change the `godot-cpp` & `godot-engine` `branch` versions to the new godot version.
2. (In godot-roguelite's case this may have been applied already if the project has been updated to a newer godot version) Go to the `godot-engine` and `godot-cpp` module url paths, which should be where their submodules where generated, and run (you can use gitbash to run git commands in that directory or just change directory in a windows console): 
	1. `git checkout <NewBranchForVersionNumber>` eg: `git checkout 4.2`
	2. `git pull`
3. Update compatibility-minimum to the new godot version in `.gdextension`
4. Remove all contents in `extern\godot-engine\bin`, make sure they regenerate after step 5 since you need the engine there to be updated if you wish to continue opening it in debug mode from editor straight from visual studio (thanks to `\.vs\launch.vs.json`).
5. In visual studio community: `Project > Delete cache and reconfigure`
6. In visual studio community: `Build > Build gdextension`
7. Open the godot project once with the new godot version. You can do this manually opening godot or just running the visual studio community debugger in (editor) mode.