Source Port: vkQuake

Game(s): *Quake*

Homepage: https://github.com/Novum/vkQuake

GitHub: https://github.com/Novum/vkQuake

#
### Why is Mac Source Ports doing a build of this port?
The port did not offer Mac builds at all.

### Versioning/Release strategy
Numbered release versions

### Build System
Meson

### Language(s)
C/C++

### Homebrew Requirements

```
brew install molten-vk vulkan-headers sdl2 libvorbis flac mad
```
### Data situation
Looks for the `id1` directory parallel to the executable, or parallel to the app bundle

### Notes
This project was originally using a rudimentary makefile that needed modifications but it's now using a different build system entirely which means the MSP fork is no longer necessary. This should help us update more often. 