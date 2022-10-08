Source Port: OpenJazz

Game(s): *Jazz Jackrabbit*

Homepage: http://www.alister.eu/jazz/oj/

GitHub: https://github.com/AlisterT/openjazz

MSP GitHub: https://github.com/MacSourcePorts/openjazz

#
### Build System
Make

### Language(s)
C/C++

### Homebrew Requirements

```
brew install sdl2 sdl2_net?
```
### Data situation
Looks for data in `~/Library/Application Support/OpenJazz`

### Notes
This one was easy except for one thing: it uses SDL1 instead of SDL2, and the `SDL_GetPrefPath()` method isn't available in SDL1. I went through the hassle of putting the `msputils.c/.h` files in the build process but then it crashed on run because it couldn't find SDL2 even though it uses SDL1. 

Recently `sdl` on Homebrew was replaced with `sdl12-compat`, which is a wrapper layer on top of `sdl2` because they want everyone off of the original `sdl`. But I guess there's a trick to using it since my usual bundling magic wasn't working. 

The `dev` branch of OpenJazz has been updated to use CMake but still uses SDL1. A fork someone did a PR for uses SDL2 but uses Make. The project also uses the whole `makefile.am` thing for `autoconf` but it crashes. 

Once I figured out the work needed to get the SDL2 fork/branch to build on Mac (the Makefile works without needing `autoconf` first) I was able to use the `SDL_GetPrefPath` thing and we were off to the races.

### MSP Fork Differences

A lot since I basically made my fork of OpenJazz be the files from the SDL2 fork, but the important file changes I made were in:
```
Makefile
ext/psmplug/stdafx.h
src/main.cpp
src/setup.cpp
```