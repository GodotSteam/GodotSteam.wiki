Change log for the **server** branch.

**Version 1.1.1 Changes**
- Changed: includes Godot header file to allow more than 5 arguments in a function
- Fixed: filterText for Steamworks SDK 1.50

**Version 1.1.0 Changes**
- Added: Apps, HTTP, Inventory, Networking, UGC, and Utils classes
- Added: related callbacks, call results, constants, and enums
- Added: headless server platform for linux
- Fixed: OSX compiling config rules

**Version 1.0.0**
- Added: missing server functions
- Fixed: missing argument in config.py
- Fixed: missing Godot include that allows more than 5 arguments per function
- Fixed: a lot of different functions
- Fixed: issue with include in register_types.cpp
- Removed: remaining depreciated functions
- Removed: functions not compatible with new networking functions

**Version 0.0.3**
- Removed: depreciated signal _client_Achieve_Status
- Removed: depreciated signal _gameplay_Stats
- Removed: depreciated signal _reputation

**Version 0.0.2**
- Added: all of the result enums
- Added: missing signals
- Changed: module folder name
- Removed: depreciated functions

**Version 0.0.1**
- Added: Added: basically everything in Steam server main