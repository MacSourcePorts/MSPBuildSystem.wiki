Source Port: OpenJKDF2

Game(s): *Jedi Knight: Dark Forces II*

Homepage: https://github.com/shinyquagsire23/OpenJKDF2

GitHub: https://github.com/shinyquagsire23/OpenJKDF2

#
### Why is Mac Source Ports doing a build of this port?
This port's author requested it. 

### Versioning/Release strategy
Versioned tags

### Build System
Cmake

### Language(s)
C/C++

### Homebrew Requirements:

```
brew install openal-soft sdl2 sdl2_mixer glew python3 imagemagick
pip3 install cogapp generate-iconset
```
### Data situation
Asks for data location on first run

### Notes
So this one requires both the `brew` items and some Python plugins via the `pip3` command. 

I was maintaining a fork of this one but the latest code packages well for macOS so I just use the project repo now.