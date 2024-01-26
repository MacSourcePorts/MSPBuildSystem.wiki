### Information
|  |  |
| ------------- | ------------- |
| Source Port  | RBDOOM-3-BFG |
| Game(s) | *DOOM 3: BFG Edition* |
| Homepage  | https://github.com/RobertBeckebans/RBDOOM-3-BFG |
| Source Code | https://github.com/RobertBeckebans/RBDOOM-3-BFG |
| Build Type: | [Mac Source Ports Build](glossary#mac-source-ports-build) |
| Port Type | [Original Source Code](glossary#original-source-code) |
| Project Build Strategy | [Project doesn’t do Mac builds](glossary#project-doesnt-do-mac-builds) |
| Source Code Strategy | [Source available](glossary#source-available) |
| Projct Release Strategy | [Versioned releases](glossary#versioned-releases) |
| Mac Support Status | [](glossary#) |
| Project Status | [Active](glossary#active) |
| Build System | CMake |
| Programming Language(s) | C/C++ |
| Data Situation | Looks in `~/Library/Application Support/RBDOOM-3-BFG/` for data |
| Homebrew Requirements | ```brew install cmake sdl2 openal-soft ffmpeg```|

### Notes
This one is simple enough

I was able to switch to just using the project's repo in the build system by specifying `-DCMAKE_PREFIX_PATH=/usr/local`. It also allows me to just use the arm64 `cmake` instead of the x86_64 one.