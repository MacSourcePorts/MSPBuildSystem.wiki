### Information
|  |  |
| ------------- | ------------- |
| Source Port  | Selaco |
| Game(s) | *Selaco* |
| Homepage  | https://github.com/CrowEater/Selaco |
| Source Code | https://github.com/CrowEater/Selaco |
| Build Type: | [Mac Source Ports Build](glossary#mac-source-ports-build) |
| Port Type | [Official Source Code](glossary#official-source-code) |
| Project Build Strategy | [Project doesn't do Mac Builds](glossary#project-doesnt-do-mac-builds) |
| Source Code Strategy | [Source available](glossary#source-available) |
| Projct Release Strategy | [Versioned releases](glossary#versioned-releases) |
| Mac Support Status | [No official Mac support](glossary#no-official-mac-support) |
| Project Status | [Active](glossary#active) |
| Build System | CMake |
| Programming Language(s) | C/C++ |
| Data Situation | Data goes in `/Users/tomkidd/Library/Application Support/Selaco-EA` |
| Homebrew Requirements |```sdl2 molten-vk```|
### Notes


### Notes:
This project is based off of GZDoom, and while they do push their source code, a particular version/fork by CrowEater works on Mac. The OpenGL version doesn't work without some work to the game's data but the Vulkan renderer works out of the box. 

Still firming up the long term strategy on how to handle this one as the project is still in active development but is also designed to shut out anything but the data it supports. 