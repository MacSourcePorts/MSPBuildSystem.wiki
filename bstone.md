### Information
|  |  |
| ------------- | ------------- |
| Source Port  | bstone |
| Game(s) | *Blake Stone: Aliens of Gold*, *Blake Stone: Planet Strike* |
| Homepage  | https://bibendovsky.github.io/bstone/ |
| Source Code | https://github.com/bibendovsky/bstone |
| Build Type: | [Mac Source Ports Build](glossary#mac-source-ports-fork) |
| Port Type | [Original Source Code](glossary#original-source-code) |
| Project Build Strategy | [Project doesn’t do Mac builds](glossary#project-doesnt-do-mac-builds) |
| Source Code Strategy | [Source available](glossary#source-available) |
| Projct Release Strategy | [Versioned releases](glossary#versioned-releases) |
| Mac Support Status | [Official Mac support, no builds](glossary#official-mac-support-no-builds) |
| Project Status | [Active](glossary#active) |
| Build System | CMake |
| Programming Language(s) | C/C++ |
| Data Situation | Looks for data in `~/Library/Application Support/bibendovsky/bstone` |
| Homebrew Requirements | ```brew install sdl2```|

### Notes

**UPDATE:** As of March 4, 2014, now using the main repo instead of a MSP fork. The differences below have been contributed back up to the parent project.

The port was already using an `Application Support` directory for saving preferences, scores, etc. so it wasn't too hard to find the spot that's gathering the search paths for data and add that directory to it. 

The use of `bibendovsky/bstone` seems to be because it's using the `SDL_GetPrefPath` function of SDL (which I hadn't seen before) and that function, while it keeps you from having to shell out to Objective-C, really wants both an org name and a project name, thus the buried directory. I'm seeing some code on GitHub sending `NULL` for the org name, so that might be a way to keep from having to use a subdirectory. 

### MSP Fork differences
```
src/jm_free.c
```
