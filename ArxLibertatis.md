Source Port: **Arx Libertatis**

Game(s): *Arx Fatalis*

Homepage: https://arx-libertatis.org

GitHub: https://github.com/arx/ArxLibertatis

#
### Why is Mac Source Ports doing a build of this port?
The port does not release Mac builds

### Versioning/Release strategy
Numbered release versions

### Build System
Cmake

### Language(s)
C/C++

### Homebrew Requirements

```
brew install cmake boost freetype sdl2 libepoxy qt5 cppunit glm openal-soft
brew install --cask inkscape
```

Granted it seems to build without `libepoxy` or `cppunit`. I assume `qt5` is really `qt@5`

### Data situation
Files go in `~/Library/Application Support/ArxLibertatis`

### Notes
This one is actually pretty simple - I'm guessing since someone also makes a command line version for Homebrew, the work of finding the data in `Application Support` has already in place. Everything is down to one executable and once I got it in a faux bundle (no info.plist) the scripts took over.

One issue is that the localization placeholder strings show up in the settings screen and I'm not sure why. Their instructions don't mention anything about needing to build differently but they might be out of date. 

**UPDATE**: The Localization error seems to be connected to the lack of localization ini files, but I'm not sure if I can just put them in the bundle or what. Need to investigate later. 