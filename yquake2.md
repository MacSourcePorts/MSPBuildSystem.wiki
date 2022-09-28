Source Port: yquake2

Game(s): *Quake II*

Homepage: https://www.yamagi.org/quake2/

GitHub: https://github.com/yquake2/yquake2

#
### Why is Mac Source Ports doing a build of this port?
The port did not offer Mac builds at all.

### Versioning/Release strategy
Tags only, but version numbers for names.

### Build System
Make

### Language(s)
C/C++

### Homebrew Requirements

```
brew install sdl2 openal-soft
```
### Data situation
Looks for data in `~/.yq2/` (`baseq2`, `music` folders, etc.)

### Notes
I have to run `dylibbundler` on the renderer and rules `.dylib` files directly because the `MSPScripts` script is designed to run on the main executable but nothing else. Same for the `lipo` routine. 