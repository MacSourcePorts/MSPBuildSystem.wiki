### Information
|  |  |
| ------------- | ------------- |
| Source Port  | Xash3d-FWGS |
| Game(s) | *Half-Life*, *Half-Life: Opposing Force*, *Half-Life: Blue Shift* |
| Homepage  | https://github.com/FWGS/xash3d-fwgs |
| Source Code | https://github.com/FWGS/xash3d-fwgs / https://github.com/FWGS/hlsdk-portable |
| Build Type | [Mac Source Ports Fork](glossary#mac-source-ports-fork) |
| MSP Fork | https://github.com/MacSourcePorts/xash3d-fwgs |
| Port Type | [Derived Source Code](glossary#derived-source-code) |
| Project Build Strategy | [Project doesn’t do Mac builds](glossary#project-doesnt-do-mac-builds) |
| Source Code Strategy | [Source available](glossary#source-available) |
| Projct Release Strategy | [No releases](glossary#no-releases) |
| Mac Support Status | [No Mac support provided](glossary#no-mac-support-provided) |
| Project Status | [Active](glossary#active) |
| Build System | waf / CMake |
| Programming Language(s) | C/C++ |
| Data Situation | Looks for data in `~/Library/Application Support/Xash3D` |
| Homebrew Requirements | ```brew install binutils llvm cmake```|

### Notes

This is actually two projects, the SDK and the main project. The SDK uses CMake and the main project uses WAF, which is the only project I have using it (so far). I'm only doing a fork of the main project.

The SDK repo has multiple branches for various mods so I'm switching between them to make the dylibs for the three games and including them all in the same bundle. 

For a while I did two different bundles for Intel and Apple Silicon on different Macs until I could figure out how to do cross compilation with WAF.

Also for an embarrassingly long time there was a random crash on startup that, long story short, boiled down to the work I did to get it to read from `~/Library/Application Support/Xash3D` but not handling string memory allocation correctly. 