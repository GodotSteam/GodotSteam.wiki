# To-Do List
Here is a short-list of additional things still needed:

**Module**
- Fix getFriendPersonaNameHistory; should be in a loop to create an array instead.
- Put getFriendFromSourceByIndex into a new function for iteration.
- Connect LobbyChatUpdate_t to callback for leaveLobby.
- Connect requestUserInformation to a callback.
- Make responses from getSyncPlatforms more user-friendly.
- Fix indicateAchievementProgress.
- Fix getAchievementAndUnlockTime to provide all data as a Dictionary.
- Add DownloadItemResult_t callback for downloadItem.
- Hook up both auth callbacks.
- Fix setItemTags.
- Fix getItemInstallInfo.
- Make friend flags for hasFriend more simplified.
- Add in more features from the Steamworks SDK.
- Finish join_requested callback/signal, rename it to join_lobby_requested, and add join_game_requested callback/signal
- Add in-engine documentation
- Break module into SteamApps.cpp, SteamFriends.cpp, SteamUsers.cpp, etc.to closer mirror SDK

**GDNative**
- Re-work everything for newest NativeScript / GDNative.

**Server**
- Continue work on basic Steam server functionality.