### Information
|  |  |
| ------------- | ------------- |
| Source Port  | Doom 64 EX+ |
| Game(s) | *DOOM 64* |
| Homepage  | https://github.com/atsb/Doom64EX-Plus |
| Source Code | https://github.com/atsb/Doom64EX-Plus |
| Build Type: | [Mac Source Ports Build](glossary#mac-source-ports-build) |
| Port Type | [Original Source Code](glossary#original-source-code) |
| Project Build Strategy | [Project doesn’t do Mac builds](glossary#project-doesnt-do-mac-builds) |
| Source Code Strategy | [Source available](glossary#source-available) |
| Projct Release Strategy | [Versioned releases](glossary#versioned-releases) |
| Mac Support Status | [No official Mac support](glossary#no-official-mac-support) |
| Project Status | [Active](glossary#active) |
| Build System | Xcode |
| Programming Language(s) | C/C++ |
| Data Situation | `DOOM64.WAD` in `~/Library/Application Support/doom64ex-plus` |
| Homebrew Requirements | ```brew install sdl2 and sdl2_net zLib libPNG FluidSynth```|

### Notes

This is one of a handful of projects using Xcode, long term I need to either give it CMake support or just figure out the command line experience needed to build it and package it with *xcodebuild* or something but in the meantime I basically put the resulting app bundle from Xcode into the `MSPBuildSystem` subdirectory and run the script on it. 

Also this project broke for a while and I sussed out the issue was that the new method of figuring out OpenGL support was broken on Mac. 