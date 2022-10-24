Source Port: R.E.L.I.V.E.

Game(s): *Oddworld: Abe's Oddysee, Oddworld: Abe's Exoddus*

Homepage: https://aliveteam.github.io/

GitHub: https://github.com/AliveTeam/alive_reversing

MSP GitHub: https://github.com/MacSourcePorts/alive_reversing

#
### Why is Mac Source Ports doing a build of this port?
The port did not offer Mac builds at all. 

### Build System
Cmake

### Language(s)
C/C++

### Homebrew Requirements
`brew install sdl2` 

### Data situation
Needs data to be in `~/Library/Application Support/Serious-Engine/serioussamfe` for First Encounter, and `~/Library/Application Support/Serious-Engine/serioussamse` for Second Encounter. Also has different builds for the different games.

### Notes
After noticing someone posting working builds, albeit unsigned loose executables, I finally figured out the deal. Those loose executables worked as long as they were in the Bin subfolder of the game data. 

To get the game to bundle I had to figure out how to have it load the dylibs it needs (`libEntites.dylib`, `libGame.dylib` and `libShaders.dylib`) from the app bundle but load all the other files elsewhere. 

Also, like wrathplaces, it loads in the ogg/vorbis libraries but does not link to it so you have to have them there, lipo'd and signed, but since they're not linked in `dylibbundler` doesn't grab them for you. 

These libraries are, for right now, in the Resources folder which is what the SDL method `SDL_GetBasePath()` returns but that's not best practice. But for now I'm using it since I suck with strings in C/C++.

### MSP Fork Differences

```
.gitignore
CMakeLists.txt
Source/relive/Exe.cpp
```