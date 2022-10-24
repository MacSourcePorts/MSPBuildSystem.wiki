## Source Port: JA2 Stracciatella

Game(s): *Jagged Alliance 2*

Homepage: https://ja2-stracciatella.github.io/

GitHub: https://github.com/ja2-stracciatella/ja2-stracciatella

#
### Build System
Cmake

### Language(s)
C/C++

### Homebrew Requirements

```
brew install sdl2
```
### Data situation
Launcher asks for data location on first run

### Notes:
The only tricks to this one are
1. It has two executables, a launcher that lets you specify things such as mods, and
2. It used `@rpath` in the executables, necessitating manual tweaking with `install_name_tool` before `dylibbundler` could do its thing
3. Because of the above, the `build_app_bundle.sh` script can't be used