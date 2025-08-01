Notes based on:
https://github.com/vorlac/godot-roguelite/wiki/#install-dependencies

# godot-roguelite dependencies:

- VCPKG seems to have a curl dependency it can't find on Ubuntu:
       sudo apt-get install curl zip unzip tar
- Python: is already installed on Ubuntu and likely unnecessary to get roguelite working.
- Scons: If you're having trouble to install pip just to install scons, just use `sudo apt install scons`
- Ninja: `sudo apt install ninja-build`