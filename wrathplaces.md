### Information
|  |  |
| ------------- | ------------- |
| Source Port  | wrathplaces |
| Game(s) | *WRATH: Aeon of Ruin* |
| Homepage  | https://github.com/atsb/wrathplaces |
| Source Code | https://github.com/atsb/wrathplaces |
| Build Type: | [Mac Source Ports Fork](glossary#mac-source-ports-fork) |
| Port Type | [Original Source Code](glossary#original-source-code) |
| Project Build Strategy | [Project doesn’t do Mac builds](glossary#project-doesnt-do-mac-builds) |
| Source Code Strategy | [Source available](glossary#source-available) |
| Projct Release Strategy | [Versioned releases](glossary#versioned-releases) |
| Mac Support Status | [Project uses our builds](glossary#project-uses-our-builds) |
| Project Status | [Active](glossary#active) |
| Build System | Make |
| Programming Language(s) | C/C++ |
| Data Situation | Needs to have the `kp1` directory from *WRATH* in the same directory as `wrathplaces.app` |
| Homebrew Requirements | ```brew install sdl2 ogg vorbis vorbisfile vorbisenc freetype libpng libjpeg```|

### Notes
Had to do a little tweaking for this one. 

First, semi-unique to this port is that while it needs things like libvorbis, libogg, etc. it doesn't use them linked in to the main executable, it loads them itself, meaning they have to be in an accessible location it can find, etc. And the same folder as the executable within the app bundle wasn't cutting it. I put them in the `Resources` directory and used the `SDL_GetBasePath` method to get the locations. Not best practice but it works. Also, it loads them up a few at a time and for some reason if it loaded `vorbisfile` before `ogg`, then it would fail to load `vorbisfile`, except it would try `vorbisfile` before `ogg`, so I had to make it load `ogg` at a different place. It's weird. 

Also this whole concept broke when I started doing the hardened runtime so I had to make an entitlements file to get around it. 

Finally, this is all for an early access game which is unfinished so I need to monitor the situation in case more changes are necessary to get the final thing running.

MSP Fork differences:

```
jpeg.c
makefile
makefile.inc
snd_ogg.c
sys.h
sys_sdl.c
sys_shared.h
```