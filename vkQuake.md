### Information
|  |  |
| ------------- | ------------- |
| Source Port  | vkquake |
| Game(s) | *Quake* |
| Homepage  | https://github.com/Novum/vkQuake |
| Source Code | https://github.com/Novum/vkQuake |
| Build Type: | [Mac Source Ports Build](glossary#mac-source-ports-build) |
| Port Type | [Original Source Code](glossary#original-source-code) |
| Project Build Strategy | [Project doesn’t do Mac builds](glossary#project-doesnt-do-mac-builds) |
| Source Code Strategy | [Source available](glossary#source-available) |
| Projct Release Strategy | [Versioned releases](glossary#versioned-releases) |
| Mac Support Status | [No Mac support provided](glossary#no-mac-support-provided) |
| Project Status | [Abandoned](glossary#abandoned) |
| Build System | Meson |
| Programming Language(s) | C/C++ |
| Data Situation | Looks for the `id1` directory parallel to the executable, or parallel to the app bundle |
| Homebrew Requirements | ```brew install molten-vk vulkan-headers sdl2 libvorbis flac mad```|

### Notes
This project was originally using a rudimentary makefile that needed modifications but it's now using a different build system entirely which means the MSP fork is no longer necessary. This should help us update more often. 