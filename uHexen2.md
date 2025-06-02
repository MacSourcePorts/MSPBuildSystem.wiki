### Information
|  |  |
| ------------- | ------------- |
| Source Port  | uHexen2 (Hammer of Thyrion) |
| Game(s) | *Hexen II* |
| Homepage  | https://sourceforge.net/projects/uhexen2/ |
| Source Code | https://github.com/sezero/uhexen2 |
| Build Type: | [Mac Source Ports Build](glossary#mac-source-ports-build) |
| Port Type | [Original Source Code](glossary#original-source-code) |
| Project Build Strategy | [Original Source Code](glossary#original-source-code) |
| Source Code Strategy | [Source available](glossary#source-available) |
| Projct Release Strategy | [No releases](glossary#no-releases) |
| Mac Support Status | [Unspecified platform support](glossary#unspecified-platform-support) |
| Project Status | [Active](glossary#active) |
| Build System | Make |
| Programming Language(s) | C/C++ |
| Data Situation | Looks for data in `~/Library/Application Support/Hexen2` |
| Homebrew Requirements | ```brew install sdl2 flac opus opusfile libvorbis```|

### Notes
I was doing a fork of this one and the Apple Silicon version had issues with OpenGL but those have been cleared up and also I figured out how to make it for different architectures without having to modify anything so I'm now just building off of the repo directly.

I was making the software and OpenGL versions to account for the issue with OpenGL on Apple Silicon but now I'm just doing the hardware version. Maybe in the future I'll do a software version for fun as well but for now this is fine. Would be ideal if it did like yquake2 where you could just choose in-game. 