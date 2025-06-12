### Information
|  |  |
| ------------- | ------------- |
| Source Port  | OpenLara |
| Game(s) | *Tomb Raider* |
| Homepage  | http://xproger.info/projects/OpenLara/ |
| Source Code | https://github.com/XProger/OpenLara |
| Build Type: | [Mac Source Ports Fork](glossary#mac-source-ports-fork) |
| MSP Fork | https://github.com/MacSourcePorts/OpenLara |
| Port Type | [Reverse Engineered Source Code](glossary#reverse-engineered-source-code) |
| Project Build Strategy | [Project doesn’t sign/notarize their App Bundles](glossary#project-doesnt-signnotarize-their-app-bundles) |
| Source Code Strategy | [Source available](glossary#source-available) |
| Projct Release Strategy | [Versioned releases from inactive project ](glossary#versioned-releases-from-inactive-project) |
| Mac Support Status | [Official Mac support and builds](glossary#no-official-mac-support-and-builds) |
| Project Status | [Active](glossary#active) |
| Build System | Xcode |
| Programming Language(s) | C/C++ |
| Data Situation | Data goes in `/Users/tomkidd/Library/Application Support/OpenLara/tr1/` |
| Homebrew Requirements |None for Xcode version|
### Notes


### Notes:
This project is insane. 95% of the code is in header files. There is one Objective-C file. The Xcode project doesn't reference anything like SDL2. The app bundle is 2.8MB.

Doing a fork at the moment to support external App Support directory. Need to do a PR. 