### Information
|  |  |
| ------------- | ------------- |
| Source Port  | iortcw |
| Game(s) | ): *Return to Castle Wolfenstein* |
| Homepage  | https://github.com/iortcw/iortcw |
| Source Code | https://github.com/MacSourcePorts/iortcw |
| Build Type: | [Mac Source Ports Build](glossary#mac-source-ports-build) |
| Port Type | [Original Source Code](glossary#original-source-code) |
| Project Build Strategy | [Project doesn't do Universal 2 App Bundles](glossary#project-doesnt-do-universal-2-app-bundles) |
| Source Code Strategy | [Source available](glossary#source-available) |
| Projct Release Strategy | [Versioned but outdated releases](glossary#versioned-but-outdated-releases) |
| Mac Support Status | [Official Mac support and builds](glossary#official-mac-support-and-builds) |
| Project Status | [Active](glossary#active) |
| Build System | Make |
| Programming Language(s) | C/C++ |
| Data Situation | Data goes in `~/Library/Application Support/RTCW/` |
| Homebrew Requirements | None. Only thing it needs is SDL2 and it comes with it. |

### Notes
Similar to [ioquake3](ioquake3) (in fact technically this source port is ioquake3 with the RTCW changes grafted in) this one is straightforward and the only library it needs comes with it. I did have to copy over the same new library for libSDL2 from ioquake3. 
