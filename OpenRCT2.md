### Information
|  |  |
| ------------- | ------------- |
| Source Port  | OpenRCT2 |
| Game(s) | *RollerCoaster Tycoon 2* |
| Homepage  | https://openrct2.org/ |
| Source Code | https://github.com/OpenRCT2/OpenRCT2/ |
| Build Type: | [Mac Source Ports Build](glossary#mac-source-ports-build) |
| MSP Fork | https://github.com/MacSourcePorts/OpenRCT2/ |
| Port Type | [Reverse Engineered Source Code](glossary#reverse-engineered-source-code) |
| Project Build Strategy | [Project does Ad Hoc signed App Bundles](glossary#project-does-ad-hoc-signed-app-bundles) |
| Source Code Strategy | [Source available](glossary#source-available) |
| Projct Release Strategy | [Versioned releases](glossary#versioned-releases) |
| Mac Support Status | [Official Mac support and builds](glossary#official-mac-support-and-builds) |
| Project Status | [Active](glossary#active) |
| Build System | CMake |
| Programming Language(s) | C/C++ |
| Data Situation | Asks for data on first run |
| Homebrew Requirements | Unclear, I think it downloads its own stuff unless you tell it otherwise.|

### Notes
This one's simple enough, though I do notice that it apparently has its own service to check for updates and then prompts the user to go to their download page. Probably a good incentive to keep up with the latest code more often. Their build is Universal 2 but not signed/notarized. 

Could also just modify the code to send them to MSP but I dunno if that's a dick move or not. 