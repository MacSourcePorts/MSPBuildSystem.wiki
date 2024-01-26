### Information
|  |  |
| ------------- | ------------- |
| Source Port  | iortcw |
| Game(s) | ): *Return to Castle Wolfenstein* |
| Homepage  | https://github.com/iortcw/iortcw |
| Source Code | https://github.com/MacSourcePorts/iortcw |
| MSP Fork | https://github.com/iortcw/iortcw |
| Build Type: | [Mac Source Ports Fork](glossary#mac-source-ports-fork) |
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

### MSP Fork differences
```
.gitignore
MP/code/libs/macosx/libSDL2-2.0.0.dylib
MP/code/libs/macosx/libSDL2main.a
MP/code/libs/macosx/libopenal.dylib
MP/code/qcommon/common.c
MP/code/qcommon/q_platform.h
MP/make-macosx-app.sh
MP/make-macosx-ub2.sh
(and so on)
```

Similar to the `ioquake3` project this one needs some help with the Universal SDL dylib and also has some level of Apple Silicon support already so I need to assess before I migrate