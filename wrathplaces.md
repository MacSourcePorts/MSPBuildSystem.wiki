Source Port: wrathplaces

Game(s): *WRATH: Aeon of Ruin*

Homepage: http://www.wrath.game

GitHub: https://github.com/atsb/wrathplaces

MSP GitHub: https://github.com/MacSourcePorts/wrathplaces

#
### Build System: 
Make

### Language(s)
C/C++

### Homebrew Requirements

```
brew install sdl2 ogg vorbis vorbisfile vorbisenc freetype libpng libjpeg
```
### Data situation
Needs to have the `kp1` directory from *WRATH* in the same directory as `wrathplaces.app`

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