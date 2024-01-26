### Information
|  |  |
| ------------- | ------------- |
| Source Port  | jk2mv |
| Game(s) | *Jedi Knight II: Jedi Outcast (multiplayer)* |
| Homepage  | https://jk2mv.org/ |
| Source Code | https://github.com/mvdevs/jk2mv / https://github.com/mvdevs/mvsdk |
| Build Type: | [Mac Source Ports Fork](glossary#mac-source-ports-fork) |
| MSP Fork | https://github.com/MacSourcePorts/jk2mv / https://github.com/MacSourcePorts/mvsdk |
| Port Type | [Original Source Code](glossary#original-source-code) |
| Project Build Strategy | [Project doesn't do Universal 2 App Bundles](glossary#project-doesnt-do-universal-2-app-bundles) |
| Source Code Strategy | [Source available](glossary#source-available) |
| Projct Release Strategy | [Versioned but outdated releases](glossary#versioned-but-outdated-releases) |
| Mac Support Status | [Official Mac support and builds](glossary#official-mac-support-and-builds) |
| Project Status | [Active](glossary#active) |
| Build System | CMake |
| Programming Language(s) | C/C++ |
| Data Situation | Data goes in `/Users/tomkidd/Library/Application Support/jk2mv` |
| Homebrew Requirements | None. Like most ioquake3-derived ports it just needs its own SDL|

### Notes
Easy enough port except for one thing - it puts its game code in a submodule, `mvsdk`. Long story short I had to make a fork of that too and then point the `jk2mv` main repo to it. So any changes that occur in there need to have both checked in. 

### MSP Fork differences
In `jk2mv`:
```
.gitignore
.gitmodules
CMakeLists.txt
build/jk2mv.entitlements
libs/zlib/gzguts.h
macsourceports_universal2.sh
src/qcommon/q_shared.h
src/qcommon/vm_local.h
src/sys/sys_public.h
src/sys/sys_unix.cpp
src/sys/sys_win32.cpp
```

In `mvsdk`:
```
CMakeLists.txt
code/cgame/cg_players.c
code/game/q_shared.h
tools/qcommon/q_platform.h
```

The changes to these are the typical stuff needed for id Tech 3 to be on Apple Silicon. I need to do a PR with the main project, or check to see if they have Apple Silicon support yet. 