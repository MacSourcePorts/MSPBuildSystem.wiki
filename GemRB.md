### Information
|  |  |
| ------------- | ------------- |
| Source Port  | gemrb |
| Game(s) | *Baldur's Gate*, *Baldur's Gate II* and *Icewind Dale* |
| Homepage  | https://gemrb.org/ |
| Source Code | https://github.com/gemrb/gemrb |
| Build Type: | [Mac Source Ports Build](glossary#mac-source-ports-build) |
| Port Type | [Reverse Engineered Source Code](glossary#reverse-engineered-source-code) |
| Project Build Strategy | [Project doesn't do Universal 2 App Bundles](glossary#project-doesnt-do-universal-2-app-bundles) |
| Source Code Strategy | [Source available](glossary#source-available) |
| Projct Release Strategy | [Versioned releases](glossary#versioned-releases) |
| Mac Support Status | [Official Mac support and builds](glossary#official-mac-support-and-builds) |
| Project Status | [Active](glossary#active) |
| Build System | CMake |
| Programming Language(s) | C/C++ |
| Data Situation | The gam launches a Cocoa window that allows the user to choose what game data to use.  |
| Homebrew Requirements | ```brew install sdl2 python@3.9```|

### Notes
This port uses a number of plugins compiled into UNIX `.so` files, a common denominator for both the Linux and macOS builds. Because there is not a Universal concept for `.so` files like there is for `.dylib` files on macOS, I originally modified the code to look for the files in `x86_64` and `arm64` subdirectories in the app bundle in order to be a Universal 2 app.

In hindsight I questioned the logic of having done this, so I have now reverted the above and the build script is now just making separate Intel and Apple Silicon builds. The Windows version is designed to use `.dll` as a format so I'm wondering if the `.so` files could be compiled into `.dylib` files on macOS and forego the whole process. 

In any event, I guess `codesign --deep` only code signs executables and `.dylib` files because it didn't codesign `.so` files so the build script has a nutty number of manual `codesign` commands as a result. 

This source port uses the `com.apple.security.cs.disable-library-validation` `com.apple.security.files.user-selected.read-write` entitlements

This source port specifies the Python paths as cmake arguments. 

## Warnings
GemRB: as of 8/10/2022, the CMake files for GemRB in the master branch were modifying the identifier of my SDL2 libraries. The issue was that they were being changed to `@loader_path/../Frameworks/libSDL2.dylib` and this causes dylibbundler to get stuck. 

If this happens in the future the following commands can fix it

```
install_name_tool -id /usr/local/lib/libSDL2.dylib /usr/local/lib/libSDL2.dylib
install_name_tool -id /opt/homebrew/lib/libSDL2.dylib /opt/homebrew/lib/libSDL2.dylib
```