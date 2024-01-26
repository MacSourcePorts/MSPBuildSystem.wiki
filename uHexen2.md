### Information
|  |  |
| ------------- | ------------- |
| Source Port  | uHexen2 (Hammer of Thyrion) |
| Game(s) | *Hexen II* |
| Homepage  | https://sourceforge.net/projects/uhexen2/ |
| Source Code | https://github.com/sezero/uhexen2 |
| Build Type: | [Mac Source Ports Build](glossary#mac-source-ports-build) |
| MSP Fork | https://github.com/MacSourcePorts/uhexen2 |
| Port Type | [Original Source Code](glossary#original-source-code) |
| Project Build Strategy | [Original Source Code](glossary#original-source-code) |
| Source Code Strategy | [Source available](glossary#source-available) |
| Projct Release Strategy | [No releases](glossary#no-releases) |
| Mac Support Status | [Unspecified platform support](glossary#unspecified-platform-support) |
| Project Status | [Active](glossary#active) |
| Build System | Make |
| Programming Language(s) | C/C++ |
| Data Situation | Looks for data in `~/Library/Application Support/Hexen2` |
| Homebrew Requirements | ```brew install sdl2 flac opus opusfile libvorbis```|

### Notes
This port was already using `Application Support` for game data, however the Makefile had to be modified (not using CMake) to allow for different architectures. Their build scripts already do some amount of work to make Universal 1 builds, the project has just gone stale long before Apple Silicon.

### MSP Fork differences
```
Makefile
```