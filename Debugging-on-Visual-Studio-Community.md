Notes based on:
https://github.com/vorlac/godot-roguelite/wiki#debugging

# Running the game from Visual Studio Community
With the godot-roguelite setup, you can run the game straight from Visual Studio Community 2022! I know right? It's amazing.

To do so just select either:
- gdextension (project): runs the game directly without even opening the editor.
or 
- gdextension (editor): opens the editor so you can run the game from there.
![Pasted image 20231101220137](https://github.com/Mangonels/godot-roguelite/assets/24245302/a48fa4a5-31e1-4c58-86dc-70fdc3d17055)
**Any changes to the code also get compiled straight into the .dll before running the game.**
## Debugging: breakpoints

You can place breakpoints and the code flow will pause on them mid through execution.
![Pasted image 20231102182450](https://github.com/Mangonels/godot-roguelite/assets/24245302/5d34446b-b7f0-46d6-af61-1603d4100580)

If you are attempting to replicate this debugging setup on your own project, make sure your .vs folder also contains godot-roguelite's `.vs/launch.vs.json` (custom launch command)