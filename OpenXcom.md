### Information
|  |  |
| ------------- | ------------- |
| Source Port  | OpenXcom |
| Game(s) | *X-COM: UFO Defense*, *X-COM: Terror from the Deep* |
| Homepage  | https://openxcom.org/ |
| Source Code | https://github.com/OpenXcom/OpenXcom/ |
| Build Type: | [Mac Source Ports Build](glossary#mac-source-ports-build) |
| Port Type | [Reverse Engineered Source Code](glossary#reverse-engineered-source-code) |
| Project Build Strategy | [Project doesn’t do Mac builds](glossary#project-doesnt-do-mac-builds) |
| Source Code Strategy | [Source available](glossary#source-available) |
| Projct Release Strategy | [Releases based off latest code](glossary#releases-based-off-latest-code) |
| Mac Support Status | [No Official Mac Support](glossary#no-official-mac-support) |
| Project Status | [Active](glossary#active) |
| Build System | CMake |
| Programming Language(s) | C/C++ |
| Data Situation | X-COM: UFO Defense goes in `~/Library/Application Support/OpenXcom/UFO` X-COM: Terror from the Deep goes in `~/Library/Application Support/OpenXcom\TFTD` |
| Homebrew Requirements | ```brew install sdl sdl_mixer sdl_gfx sdl_image yaml-cpp```|

### Notes:
Yes this one needs SDL1 stuff. Yes SDL1 exists on Homebrew for Apple Silicon. Yes, Homebrew will now constantly remind you SDL1 is deprecated. 