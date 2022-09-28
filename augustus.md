Source Port: augustus

Game(s): *Caesar III*

Homepage: https://github.com/Keriew/augustus

GitHub: https://github.com/Keriew/augustus

#
### Why is Mac Source Ports doing a build of this port?
The port does make a Mac build but it's Intel-only and unsigned

### Versioning/Release strategy
Numbered release versions

### Build System
Cmake

### Language(s)
C/C++

### Homebrew Requirements

```
brew install sdl2 sdl2_mixer libpng
```
### Data situation
Asks for the location of the data on first run. 

### Notes
So, here's the deal. 

[`augustus`](augustus) (this port) is a fork of [`julius`](julius) (and so, our fork, when we did one, was a fork of `augustus`). Both `augustus` and `julius` play *Ceasar III*. 

`julius` aims to be as close to the original game and source code as possible, both for the sake of recreation/preservation but also because it maintains compatibility with saved game files (so, theoretically if you had an old *Caesar III* save from somewhere it would work with `julius`, but I haven't tested this. )

`augustus` is a fork of `julius` that offers several quality of life improvements (like being able to zoom in) but at the cost of saved game compatiblity. 

I originally forked `augustus` and then later realized that I couldn't fork `julius` because GitHub does not allow you to fork two different repos that are forks of each other (despite the name change). Therefore in the case of `julius`, I originally just cloned the original repo and added the `macsourceports_universal2.sh` file to it. The only difference is the names used in the scripts. 

Since migrating to the new MSPBuildSystem, I now just use clones of both. 

Other than this fork nonsense the two ports are straightforward. 