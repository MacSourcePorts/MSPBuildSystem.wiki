### Information
|  |  |
| ------------- | ------------- |
| Source Port  | eduke32 |
| Game(s) | *Ion Fury* (also other Build Engine games) |
| Homepage  | https://voidpoint.io/terminx/eduke32 |
| Source Code | https://voidpoint.io/terminx/eduke32 |
| Build Type: | [Mac Source Ports Fork](glossary#mac-source-ports-fork) |
| MSP Fork | https://github.com/MacSourcePorts/eduke32 |
| Port Type | [Original Source Code](glossary#original-source-code) |
| Project Build Strategy | [Project doesn’t do Mac builds](glossary#project-doesnt-do-mac-builds) |
| Source Code Strategy | [Source available](glossary#source-available) |
| Projct Release Strategy | [Releases based off latest code](glossary#releases-based-off-latest-code) |
| Mac Support Status | [No official Mac support](glossary#no-official-mac-support) |
| Project Status | [Active](glossary#active) |
| Build System | Make |
| Programming Language(s) | C/C++ |
| Data Situation | Data goes in `/Users/tomkidd/Library/Application Support/EDuke32` |
| Homebrew Requirements | ```brew install sdl2 libvpx```|

### Notes:
Builds simply enough but it's having issues on my M1 Max MBP that it wasn't having on my M1 Mini. Needs further investigation, possibly more up to date code. 

### MSP Fork differences
Too many to list. This project required a lot of work to build on Mac at all (it used to build fine) and it might be worth revisiting to see if the main project still has so many issues. 