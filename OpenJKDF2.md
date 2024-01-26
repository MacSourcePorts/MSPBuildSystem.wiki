### Information
|  |  |
| ------------- | ------------- |
| Source Port  | OpenJKDF2 |
| Game(s) | *Jedi Knight: Dark Forces II* |
| Homepage  | https://github.com/shinyquagsire23/OpenJKDF2 |
| Source Code | https://github.com/shinyquagsire23/OpenJKDF2 |
| Build Type: | [Mac Source Ports Build](glossary#mac-source-ports-build) |
| Port Type | [Original Source Code](glossary#original-source-code) |
| Project Build Strategy | [Project doesn’t do Mac builds](glossary#project-doesnt-do-mac-builds) |
| Source Code Strategy | [Source available](glossary#source-available) |
| Projct Release Strategy | [Versioned releases](glossary#versioned-releases) |
| Mac Support Status | [Official Mac support and builds](glossary#official-mac-support-and-builds) |
| Project Status | [Active](glossary#active) |
| Build System | CMake |
| Programming Language(s) | C/C++ |
| Data Situation | Asks for data location on first run |

### Homebrew Requirements:

```
brew install openal-soft sdl2 sdl2_mixer glew python3 imagemagick
pip3 install cogapp generate-iconset
```

### Notes
So this one requires both the `brew` items and some Python plugins via the `pip3` command. 

I was maintaining a fork of this one but the latest code packages well for macOS so I just use the project repo now.