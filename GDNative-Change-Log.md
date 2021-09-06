Change log for the **gdnative** branch.

**Version 3.0.1 Changes**
- Fixed: two issues with godotsteam.cpp that causes compiling error on Linux

**Version 3.0.0 Changes**
- Added: all missing functions to bring GDNative version in-line with module version
- Changed: rebuilt and restructured layout of project folder
- Removed: enums as they don't work in GDNative
- Removed: default arguments for functions as they don't work in GDNative

**Version 2.1.0 Changes**
- Added: Steamworks P2P functions thanks to Antokolos

**Version 2.0.0 Changes**
- Added: all current GodotSteam functions and signals
- Added: godotsteam.h file
- Changed: compile process; big thanks to **willnationsdev**
- Changed: various parts of the CPP files
- Removed: pre-compiled TSCN and TRES files

**Version 1.1.0 Changes**
- Added: godotsteam.h file
- Added: getCurrentGameLanguage
- Changed: various parts of the CPP files
- Added: Pre-compiled engines and templates for Linux, Mac, and Windows
- Removed: pre-compiled TSCN and TRES files
- Added: change log to documentation
- Changed: minor things in godotsteam.cpp

**Version 1.0.0 Changes**
- Added: most pre-existing GodotSteam code over
- Added: GodotSteam GDNative documentation
- Changed: SConstruct file from GDNative to support architecture recognition or accept bit arguement in SCONS
- Bugs: Windows does not work for compiling yet, waiting for GDNative update