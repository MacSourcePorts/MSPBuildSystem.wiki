### Information
|  |  |
| ------------- | ------------- |
| Source Port  | OpenEnroth |
| Game(s) | *Might and Magic VII* |
| Homepage  | https://github.com/OpenEnroth/OpenEnroth |
| Source Code | https://github.com/OpenEnroth/OpenEnroth |
| Build Type: | [Mac Source Ports Fork](glossary#mac-source-ports-fork) |
| MSP Fork | https://github.com/MacSourcePorts/OpenEnroth |
| Port Type | [Reverse Engineered Source Code](glossary#reverse-engineered-source-code) |
| Project Build Strategy | [Project doesn't do Universal 2 App Bundles](glossary#project-doesnt-do-universal-2-app-bundles) |
| Source Code Strategy | [Source available](glossary#source-available) |
| Projct Release Strategy | [Versioned releases](glossary#versioned-releases) |
| Mac Support Status | [Official Mac support and builds](glossary#official-mac-support-and-builds) |
| Project Status | [Active](glossary#active) |
| Build System | CMake |
| Programming Language(s) | C/C++ |
| Data Situation | Data goes in `~/Library/Application Support/OpenEnroth` |
| Homebrew Requirements | ```brew install cmake ffmpeg openal-soft sdl2```|

### Notes

Had to add ability to look in `~/Library/Application Support/OpenEnroth` manually, also the project requires shader scripts which I had to bundle in and also modify the code to look in the app bundle for them. 

Also requires setting the locations of openal-soft and zlib manually, which the build script does. 