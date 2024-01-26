### Information
|  |  |
| ------------- | ------------- |
| Source Port  | shockolate |
| Game(s) | *System Shock* |
| Homepage  | https://github.com/Interrupt/systemshock |
| Source Code | https://github.com/Interrupt/systemshock |
| Build Type: | [Mac Source Ports Fork](glossary#mac-source-ports-fork) |
| MSP Fork | https://github.com/MacSourcePorts/systemshock |
| Port Type | [Original Source Code](glossary#original-source-code) |
| Project Build Strategy | [Project doesn't do App Bundles](glossary#project-doesnt-do-app-bundles) |
| Source Code Strategy | [Source available](glossary#source-available) |
| Projct Release Strategy | [Versioned but outdated releases](glossary#versioned-but-outdated-releases) |
| Mac Support Status | [Official Mac support and builds](glossary#official-mac-support-and-builds) |
| Project Status | [Active](glossary#active) |
| Build System | CMake |
| Programming Language(s) | C/C++ |
| Data Situation | Data goes in `/Users/tomkidd/Library/Application Support/systemshock/res` |
| Homebrew Requirements | ```brew install sdl2 sdl2_mixer```|

### Notes
I had to (just now) modify the CMakeLists.txt to remove the check to make sure SDL2_Mixer was 2.0.4 or higher. Looks like SDL2 2.0.4 was the last version for a long time but 2.5 and beyond (currently 2.6.1) were released within the last two weeks. The check should work but (since 2.6.1 > 2.0.4) but it's not for some reason. 

Also the `macsourceports_universal2.sh` script makes two versions, one with hardware rendering and one without. Hardware accelleration has some issues on Apple Silicon so there's options for those who want it. I list it as two different downloads on MacSourcePorts.com.

Also this project I've added some logic to in order to find the game data outside of the bundle. It probably should be modified further to use the new `MSPUtils` code to unify the process of finding the folder. Or use that SDL method.

### MSP Fork differences:
Too many to list. The code needed for a couple of things are just grafted in. This one might be tricky to migrate because it's both requiring a bunch of stuff as well as using a tag-based release system. 