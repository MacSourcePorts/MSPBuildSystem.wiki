Source Port: Return to the Roots

Game(s): *The Settlers II*

Homepage: https://www.siedler25.org/

GitHub: https://github.com/Return-To-The-Roots/s25client

MSP GitHub: https://github.com/MacSourcePorts/s25client

#
### Why is Mac Source Ports doing a build of this port?
This port only had unsigned Intel builds.

### Build System
Cmake

### Language(s)
C/C++

### Homebrew Requirements
`brew install boost sdl2 sdl2_mixer gettext miniupnpc` 

### Data situation
Needs data to be in `~/Library/Application Support/Return to the Roots`.

### Notes
This one is a little tricky since it builds its own video and audio libraries which have to have some level of `dylibbundler` run on them manually. 

### MSP Fork Differences

```
CMakeLists.txt
```