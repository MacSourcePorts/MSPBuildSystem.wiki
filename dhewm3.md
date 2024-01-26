### Information
|  |  |
| ------------- | ------------- |
| Source Port  | dhewm3 |
| Game(s) | *DOOM 3* |
| Homepage  | https://dhewm3.org/ |
| Source Code | https://github.com/dhewm/dhewm3 |
| Build Type: | [Mac Source Ports Fork](glossary#mac-source-ports-fork) |
| MSP Fork | https://github.com/MacSourcePorts/dhewm3 |
| Port Type | [Original Source Code](glossary#original-source-code) |
| Project Build Strategy | [Project doesn’t do Mac builds](glossary#project-doesnt-do-mac-builds) |
| Source Code Strategy | [Source available](glossary#source-available) |
| Projct Release Strategy | [Versioned releases](glossary#versioned-releases) |
| Mac Support Status | [Project uses our builds](glossary#project-uses-our-builds) |
| Project Status | [Active](glossary#active) |
| Build System | CMake |
| Programming Language(s) | C/C++ |
| Data Situation | Looks for data in `~/Library/Application Support/dhewm3/` |
| Homebrew Requirements | ```brew install sdl2 openal-soft```|

### Notes
Similar deal to yquake2 - mostly straighforward Makefile, manual need to reference `openal-soft`, and manual `lipo` on `.dylib` files. 

This project actually prefers we do the build as the main dev does not own a Mac

### MSP Fork differences
```
.gitignore
doom3.icns
macsourceports_universal2.sh
CMakeLists.txt
neo/framework/Common.cpp
```

`neo/framework/Common.cpp` changes appear to be to enable the finding of the `.dylib` files int the bundle itself. I should discuss it with @Doomed_Daniel about doing a PR for it. 