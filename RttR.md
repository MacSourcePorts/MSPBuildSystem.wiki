### Information
|  |  |
| ------------- | ------------- |
| Source Port  | Return to the Roots |
| Game(s) | *The Settlers II* |
| Homepage  | https://www.siedler25.org |
| Source Code | https://github.com/Return-To-The-Roots/s25client |
| Build Type: | [Mac Source Ports Fork](glossary#mac-source-ports-fork) |
| MSP Fork | https://github.com/MacSourcePorts/s25client |
| Port Type | [Reverse Engineered Source Code](glossary#reverse-engineered-source-code) |
| Project Build Strategy | [Project doesn't do Universal 2 App Bundles](glossary#project-doesnt-do-universal-2-app-bundles) |
| Source Code Strategy | [Source available](glossary#source-available) |
| Projct Release Strategy | [Versioned but outdated releases](glossary#versioned-but-outdated-releases) |
| Mac Support Status | [Official Mac support and builds](glossary#official-mac-support-and-builds) |
| Project Status | [Active](glossary#active) |
| Build System | CMake |
| Programming Language(s) | C/C++ |
| Data Situation | Needs data to be in `~/Library/Application Support/Return to the Roots` |
| Homebrew Requirements | ```brew install boost sdl2 sdl2_mixer gettext miniupnpc```|

### Notes
This one is a little tricky since it builds its own video and audio libraries which have to have some level of `dylibbundler` run on them manually. 

### MSP Fork Differences

```
CMakeLists.txt
```