### Information
|  |  |
| ------------- | ------------- |
| Source Port  | R.E.L.I.V.E. (alive_reversing) |
| Game(s) | *Oddworld: Abe's Oddysee*, *Oddworld: Abe's Exoddus* |
| Homepage  | https://aliveteam.github.io/ |
| Source Code | https://github.com/AliveTeam/alive_reversing |
| Build Type: | [Mac Source Ports Fork](glossary#mac-source-ports-fork) |
| MSP Fork | https://github.com/MacSourcePorts/alive_reversing |
| Port Type | [Reverse Engineered Source Code](glossary#reverse-engineered-source-code) |
| Project Build Strategy | [Project doesn’t do Mac builds](glossary#project-doesnt-do-mac-builds) |
| Source Code Strategy | [Source available](glossary#source-available) |
| Projct Release Strategy | [Versioned but outdated releases](glossary#versioned-but-outdated-releases) |
| Mac Support Status | [Official Mac support and builds](glossary#official-mac-support-and-builds) |
| Project Status | [Active](glossary#active) |
| Build System | CMake |
| Programming Language(s) | C/C++ |
| Data Situation | Needs data to be in `~/Library/Application Support/Serious-Engine/Oddworld/AO` for Abe's Odyssee, and `~/Library/Application Support/Oddworld/AO` for Abe's Exoddus. Also has different builds for the different games. |
| Homebrew Requirements | ```brew install sdl2```|

### Notes

(are these for Serious Engine?)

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