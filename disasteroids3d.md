### Information
|  |  |
| ------------- | ------------- |
| Source Port  | disasteroids3d |
| Game(s) | *Disasteroids 3D* |
| Homepage  | http://www.lmnopc.com/disasteroids3d/ |
| Source Code | https://github.com/tomkidd/disasteroids3d |
| Build Type: | [Mac Source Ports Fork](glossary#mac-source-ports-fork) |
| MSP Fork | https://github.com/MacSourcePorts/disasteroids3d |
| Port Type | [Original Source Code](glossary#original-source-code) |
| Project Build Strategy | [Project doesn’t do Mac builds](glossary#project-doesnt-do-mac-builds) |
| Source Code Strategy | [Source available](glossary#source-available) |
| Projct Release Strategy | [Releases based off latest code](glossary#releases-based-off-latest-code) |
| Mac Support Status | [Official Mac support and builds](glossary#official-mac-support-and-builds) |
| Project Status | [Inactive](glossary#inactive) |
| Build System | Make |
| Programming Language(s) | C/C++ |
| Data Situation | Comes with data, full game |
| Homebrew Requirements | ```brew install sdl2 sdl2_mixer```|

### Notes
Easiest/quickest port to build hands down.

### MSP Fork differences
```
.gitignore
Makefile
disasteroids3d.icns
macsourceports_universal2.sh
```

This is the rare fork we can continue to maintain in light of the new process since we control the base game. 