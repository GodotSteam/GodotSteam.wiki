Short lists of things still needed to do with the project.

***
### Current Class Implementation</h2>
All Steamworks classes are implemented in the module.

- ~~Apps _(complete)_~~
- ~~Controller _(depreciated)_~~
- ~~Friends _(complete)_~~
- ~~Game Search _(complete)_~~
- ~~HTML Surface _(complete)_~~
- ~~HTTP _(complete)_~~
- ~~Input _(complete)_~~
- ~~Inventory _(complete)_~~
- ~~Matchmaking _(complete)_~~
- ~~Matchmaking Servers _(complete)_~~
- ~~Music _(complete)_~~
- ~~Music Remote _(complete)_~~
- ~~Networking _(complete)_~~
- ~~Networking Sockets _(complete)_~~
- ~~Networking Utils _(complete)_~~
- ~~Parties _(complete)_~~
- ~~RemotePlay _(complete)_~~
- ~~Remote Storage _(complete)_~~
- ~~Screenshots _(complete)_~~
- ~~UGC _(complete)_~~
- ~~User _(complete)_~~
- ~~User Stats _(complete)_~~
- ~~Utils _(complete)_~~
- ~~Video _(complete)_~~

***

### Both Modules

- Fix _get_app_dependencies_result call result, missing array of app dependencies.
- sendHTTPRequest and sendHTTPRequestAndStreamResponse might need fixed up.
- getConnectedControllers() doesn't send back any data.
- Hybrid Godot high-level networking and Steamworks P2P example.
- Should inventory handle be sent back to user?
- Fix SetPNGIcon64x64 in Music Remote.
- Fix updateCurrentEntryCoverArt in Music Remote.
- Complete tutorials for each section of Steamworks.
- Look through and alter auth session functions.
- Modify getRelayNetworkStatus to have default null but allow user to input for details.
- NetworkingSockets and NetworkingUtils are both in beta still, go back through every single function again.
- ~~Create auto-patch script for MinGW users.~~ Virtually impossible due to growing number of bugs with each attempt.
- ~~Tutorial on exporting and shipping games with GodotSteam.~~
- ~~Connect requestUserInformation to a callback.~~
- ~~Make responses from getSyncPlatforms more user-friendly.~~
- ~~Fix getAchievementAndUnlockTime to provide all data as a Dictionary.~~
- ~~Add DownloadItemResult_t callback for downloadItem.~~
- ~~Hook up both auth callbacks.~~
- ~~Fix setItemTags.~~
- ~~Fix getItemInstallInfo.~~
- ~~Finish join_requested callback/signal, rename it to join_lobby_requested, and add join_game_requested callback/signal.~~
- ~~Add in-editor documentation.~~
- ~~Fix k_ESteamInputType_GenericXInput not being a declared identifier in getInputTypeForHandle.~~ Steamworks SDK Docs are incorrect for this type.
- ~~triggerRepeatedHapticPulse has "too many arguments" and errors out compiling.~~
- ~~SetCookie has too many arguments for Godot.~~
- ~~fileLoadDialogResponse needs list of strings pointer fixed.~~			
- ~~Figure out Steam callback warning during compiling (offsetof within non-standard-layout type).~~
- ~~Fix Steam overlay in Linux.~~
- ~~Russian character sets do not show up (Unicode issue?), just sends back blank strings or characters.~~
- ~~Implement all missing bIOFailure booleans in call results.~~
- ~~Fix getLobbyDataByIndex causes crash.~~
- ~~Function getSteamID causes crash in cross-compiled editor from Linux to Windows.~~
- ~~Add if/else for io failure in call results.~~
- ~~Create tutorial on rich presence.~~

***

### GDNative
- Re-work everything for newest NativeScript / GDNative after Godot 4 is released.

***

### Server
- Create dedicated server tutorial.
- ~~Continue work on basic Steam server functionality.~~