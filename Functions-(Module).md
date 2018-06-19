Here is a list of all the functions available in the GodotSteam module. Many will reference appID or steamID. AppID always references to a game, applications, or DLC's ID number in Steam. The steamID, however, can reference a user, lobby session, server, or such.

***

### Basics
**steamInit()**
- Starts up the Steam API.

**isSteamRunning()**
- Check if the Steam client is running.
- _Returns 1 if Steam is running and 0 if not._

**restartAppIfNecessary( _int_ appID )**
- Checks if your executable was launched through Steam and relaunches it through Steam if it wasn't.
- _Returns bool._

**run_callbacks()**
- From my understanding, this should be run often if you are expecting them. Should be called in the _process(true) function.

***

### Apps
**isSubscribed()**
- Checks if the active user is subscribed to the current App ID.

**isLowViolence()**
- Checks if the license owned by the user provides low violence depots.

**isCybercafe()**
- Checks whether the current App ID is for Cyber Cafes.

**isVACBanned()**
- Does the user have a VAC ban for this game.

**getCurrentGameLanguage()**
- Get the user's current game language (ie. english, russian, french).

**getAvailableGameLanguages()**
- Gets a comma separated list of the languages the current app supports.

**isSubscribedApp( _int_ value )**
- Checks ownership of another game related to yours: a demo, etc.

**isDLCInstalled( _int_ value )**
- Checks if the user owns a specific DLC and if the DLC is installed.

**getEarliestPurchaseUnixTime( _int_ value )**
- Returns the Unix time of the purchase of the app.

**isSubscribedFromFreeWeekend()**
- Checks if the user is subscribed to the current app through a free weekend.

**getDLCCount()**
- Get the total number of DLC installed for this application/game.

**getDLCDataByIndex()**
- Returns metadata for a DLC by index.

**installDLC( _int_ value )**
- Install control for optional DLC.

**uninstallDLC( _int_ value )**
- Uninstall control for optional DLC.

**getCurrentBetaName()**
- Checks if the user is running from a beta branch, and gets the name of the branch if they are.

**markContentCorrupt( _bool_ missingFilesOnly )**
- Allows you to force verify game content on next launch.

**getInstalledDepots( _int_ appID, _int_ depots, _int_ maxDepots )**
- Gets a list of all installed depots for a given App ID in mount order.

**getAppInstallDir( _int_ appID )**
- Gets the install folder for a specific AppID.

**isAppInstalled( _int_ appID )**
- Check if given application/game is installed, not necessarily owned.

**getAppOwner()**
- Gets the Steam ID of the original owner of the current app. If it's different from the current user then it is borrowed.

**getLaunchQueryParam( _string_ key )**
- Gets the associated launch parameter if the game is run via steam://run/<appid>/?param1=value1;param2=value2;param3=value3 etc.

**getAppBuildId()**
- Returns the build ID for this application; will change based on backend updates.

**getFileDetails( _string_ filename )**
- Asynchronously retrieves metadata details about a specific file in the depot manifest.

**hasOtherApp( _int_ appID )**
- _Removed in Godot 3 module_
- Does the user own the given application/game for this appID?

***

### Controller

**activateActionSet( _int_ controllerHandle, _int_ actionSetHandle )**
- Reconfigure the controller to use the specified action set.

**getActionSetHandle( _string_ actionSetName )**
- Lookup the handle for an action set.

**getAnalogActionData( _int_ controllerHandle, _int_ analogActionHandle )**
- Returns the current state of the supplied analog game action.

**getAnalogActionHandle( _string_ actionName )**
- Get the handle of the specified analog action.

**getAnalogActionOrigins _int_ controllerHandle, _int_ actionSetHandle, _int_ analogActionHandle )**
- Get the origin(s) for an analog action within an action.

**getConnectedControllers()**
- Get current controllers handles.

**getControllerForGamepadIndex( _int_ index )**
- Returns the associated controller handle for the specified emulated gamepad.

**getCurrentActionSet( _int_ controllerHandle )**
- Get the currently active action set for the specified controller.

**getDigitalActionData( _int_ controllerHandle, _int_ digitalActionHandle )**
- Returns the current state of the supplied digital game action.

**getDigitalActionHandle( _string_ actionName )**
- Get the handle of the specified digital action.

**getDigitalActionOrigins( _int_ controllerHandle, _int_ actionSetHandle, _int_ digitalActionHandle )**
- Get the origin(s) for an analog action within an action.

**getGamepadIndexForController( _int_ controllerHandle )**
- Returns the associated gamepad index for the specified controller.

**getMotionData( _int_ controllerHandle )**
- Returns raw motion data for the specified controller.

**init()**
- Start SteamControllers interface.

**runFrame()**
- Syncronize controllers.

**showBindingPanel( _int_ controllerHandle )**
- Invokes the Steam overlay and brings up the binding screen.

**shutdown()**
- Stop SteamControllers interface.

**triggerVibration( _int_ controllerHandle, _int_ leftSpeed, _int_ rightSpeed )**
- Trigger a vibration event on supported controllers.

***

### Friends

**getFriendCount()**
- Get the number of friends the user has.

**getPersonaName()**
- Get the user's Steam username.

**getFriendPersonaName( _int_ steamID )**
- Get the given user's Steam username.

**setGameInfo( _string_ server key, _string_ server value )**
- Set the game information in Steam; used in 'View Game Info'. Must be set as a key/value pair; multiple may be set.

**clearGameInfo()**
- Clear the game information in Steam; used in 'View Game Info'.

**inviteFriend( _int_ steamID, _string_ connection )**
- Invite friend to current game/lobby.  Connection string is usually an IP address and port.

**setPlayedWith( _int_ steamID )**
- Set player as 'Played With' for current game.

**getRecentPlayers()**
- Get list of players user has recently played game with.

**getFriendAvatar( _int_ size )**
- Get player's avatar.

**activateGameOverlay( _string_ dialog )**
- Activates the overlay with optional dialog to open the following: "Friends", "Community", "Players", "Settings", "OfficialGameGroup", "Stats", "Achievements", "LobbyInvite".

**activateGameOverlayToUser( _string_ url, _int_ steamID )**
- Activates the overlay to the following: "steamid", "chat", "jointrade", "stats", "achievements", "friendadd", "friendremove", "friendrequestaccept", "friendrequestignore".

**activateGameOverlayToWebPage( _string_ url )**
- Activates the overlay with specified web address.

**activateGameOverlayToStore( _int_ appID )**
- Activates the overlay with the application/game Steam store page.

**activateGameOverlayInviteDialog( _int_ steamID )**
- Activates game overlay to open the invite dialog. Invitations will be sent for the provided lobby.

**getUserSteamGroups()**
- Get list of user's Steam groups; a mix of different Steamworks API group functions.

**getUserSteamFriends()**
- Get a list of user's Steam friends; a mix of different Steamworks API friend functions.

**activateGameOverlayInviteDialog( _int_ steamID )**
- Activates game overlay to open the invite dialog. Invitations will be sent for the provided lobby.

***

### Matchmaking

**createLobby( _int_ lobby type, _int_ max members )**
- Create a lobby on the Steam servers, if private the lobby will not be returned by any RequestLobbyList() call.

**joinLobby( _int_ lobby ID )**
- Join an existing lobby.

**leaveLobby( _int_ lobby ID )**
- Leave a lobby, this will take effect immediately on the client side, other users will be notified by LobbyChatUpdate_t callback.

**inviteUserToLobby( _int_ lobby ID, _int_ steamID )**
- Invite another user to the lobby, the target user will receive a LobbyInvite_t callback, will return true if the invite is successfully sent, whether or not the target responds.

***

### Music

**musicIsEnabled()**
- Is Steam music enabled?

**musicIsPlaying()**
- Is Steam music playing something?

**musicGetVolume()**
- Get the volume level of the music. Returned as a float.

**musicPause()**
- Pause whatever Steam music is playing.

**musicPlay()**
- Play current track/album.

**musicPlayNext()**
- Play next track/album.

**musicPlayPrev()**
- Play previous track/album.

**musicSetVolume( _float_ value )**
- Set the volume of Steam music. Must pass a float between 0.0 and 1.0.

***

### Remote Storage

**fileWrite( _string_ file, _void_ data, _int_ data )**
- Write user file to remote online storage.

**fileRead( _string_ file, _void_ data, _int_ data to read) **
- Read user file from remote online storage.
- _Returns a Dictionary with d["ret"] and d["buf"]._

**fileForget( _string_ file )**
- Deletes the file from remote storage, but leaves it on the local disk and remains accessible from the API.
- _Returns 1 if forgotten, 0 if not._

**fileDelete( _string_ file )**
- Delete user file from remote online storage.
- _Return 1 if deleted successfully, 0 if not._

**fileExists( _string_ file )**
- Check if a remote file exists.
- _Returns 1 if it does, 0 if it does not._

**filePersisted( _string_ file )**
- Checks if a specific file is persisted in the Steam Cloud.  **Depreciated: PS3 Only**
- _Returns 1 if it has, 0 if it has not._

**getFileSize( _string_ file )**
- Get the size of the current file.
- _Returns the file size in bytes._

**getFileTimestamp( _string_ file )**
- Get the timestamp of when the file was uploaded.
- _Returns datetime in Unix format._

**getFileCount()**
- Get the number of files saved on Steam Cloud.
- _Returns an integer; the number of files present for the current user, including files in subfolders._

**isCloudEnabledForAccount()**
- Check if Cloud Saves/Storage is enabled for the user's account.
- _Returns 1 if enabled, 0 if not._

**isCloudEnabledForApp()**
- Check if Cloud Saves/Storage is enabled for the application.
- _Returns 1 if enabled, 0 if not._

**setCloudEnabledForApp( _bool_ enabled )**
- Enable or disable Steam Cloud for this application. This must only ever be called as the direct result of the user explicitly requesting that it's enabled or not. This is typically accomplished with a checkbox within your in-game options.
- _Returns bool._

**getFileNameAndSize( _int_ file )**
- Gets the file name and size of a file from the index.

**getQuota()**
- Gets the number of bytes available, and used on the users Steam Cloud storage.

**getSyncPlatforms( _string_ file )**
- Obtains the platforms that the specified file will synchronize to.

***

### Screenshots

**hookScreenshots( _bool_ hook )**
- Toggles whether the overlay handles screenshots.

**isScreenshotsHooked()**
- Checks if the app is hooking screenshots.

**triggerScreenshot()**
- Causes the Steam overlay to take a screenshot.

**writeScreenshot( _array_ data, _int_ width, _int_ height )**
- Writes a screenshot to the user's Steam screenshot library.

**addScreenshotToLibrary( _string_ filename, _string_ thumbnail name, _int_ width, _int_ height )**
- Adds a screenshot to the user's Steam screenshot library from disk.

**setLocation( _int_ screenshot, _string_ location )**
- Sets optional metadata about a screenshot's location.

***

### UGC (User Generated Content) / Workshop

**getNumSubscribedItems()**
- Number of subscribed items.

**getItemState( _int_ file ID )**
- Get EItemState flags about item on this client.

**downloadItem( _int_ file ID, _bool_ high priority )**
- Download new or update already installed item. If returns true, wait for DownloadItemResult_t. If item is already installed, then files on disk should not be used until callback received.

**suspendDownloads( _bool_ suspend )**
- SuspendDownloads( true ) will suspend all workshop downloads until SuspendDownloads( false ) is called or the game ends.

***

### Users

**getSteamID()**
- Get the user's Steam ID (ID64).
- _Returns Steam ID64_

**loggedOn()**
- Check, true/false, if user is logged into Steam currently.

**getPlayerSteamLevel()**
- Get the user's Steam level.

**getUserDataFolder()**
- Get the user's Steam installation path.

**advertiseGame( _string_ server IP, _int_ port )**
- (LEGACY FUNCTION) Set data to be replicated to friends so that they can join your game.

**getGameBadgeLevel( _int_ series, _bool_ foil )**
- Trading Card badges data access, if you only have one set of cards, the series will be 1.

**getAuthSessionTicket()**
- Get an authentication ticket.

**cancelAuthTicket( _int_ ticket )**
- Cancels an authentication ticket.

**beginAuthSession( _int_ ticket, _int_ steamID )**
- Authenticate the ticket from the entity's Steam ID to be sure it is valid and isn't reused.

**endAuthSession(( _int_ steamID )**
- Ends an authentication session.

***

### User Statistics

**getAchievement( _string_ name )**
-Return true/false if use has given achievement. Must be name given in Steamworks backend.

**getStatInt( _string_ name )**
- Get the value of an integer statistic. Must be name given in Steamworks backend.

**getStatFloat( _string_ name )**
- Get the value of a float statistic. Must be name given in Steamworks backend.

**resetAllStats( _bool_ achievements too )**
- Reset all Steam statistics; optional to reset achievements.

**requestCurrentStats()**
-  Request all statistics and achievements from Steam servers.

**setAchievement( _string_ name )**
- Set a given achievement. Must be the name given in Steamworks backend.

**setStatFloat( _string_ name, _float_ value )**
- Set a statistic. Must be the name given in Steamworks backend.

**setStatInt( _string_ name, _int_ value )**
- Set a statistic. Must be the name given in Steamworks backend.

**storeStats()**
- Store all statistics, and achievements, on Steam servers; must be called to "pop" achievements.

**clearAchievement( _string_ name )**
- Clears a given achievement. Must be the name given in Steamworks backend.

**getAchievementDisplayAttribute( _string_ name, _string_ key )**
- Get general attributes for an achievement.

**getAchievementName( _int_ achievement )**
- Gets the 'API name' for an achievement index.

**getAchievementIcon( _string_ name )**
- Gets the icon for an achievement.

**getNumberOfCurrentPlayers()**
- Asynchronously retrieves the total number of players currently playing the current game. Both online and in offline mode.

**findLeaderboard( _string_ name )**
- Find a given leaderboard, by name.

**getLeaderboardName()**
- Get the name of a leaderboard.

**getLeaderboardEntryCount()**
- Get the total number of entries in a leaderboard, as of the last request.

**downloadLeaderboardEntries( _int_ start, _int_ end, _int_ type )**
- Request all rows for friends of user.

**downloadLeaderboardEntriesForUsers( _array_ users ID )**
- Request a maximum of 100 users with only one outstanding call at a time.

**uploadLeaderboardScore( _int_ score, _bool_ keep best )**
- Upload a leaderboard score for the user.

**getDownloadedLeaderboardEntry( _string_ handle, _int_ entry count )**
- Once all entries are accessed, the data will be freed up and the handle will become invalid, use this to store it.

**updateLeaderboardHandle( _string_ handle )**
- Update the currently used leaderboard handle.

**getLeaderboardHandle()**
- Get the currently used leaderboard handle.

**getLeaderboardEntries()**
- Get the currently used leaderboard entries.

**getAchievementAndUnlockTime( _string_ name, _bool_ achieved, _int_ unlock time )**
- Get the achievement status, and the time it was unlocked if unlocked (in seconds since January 1, 19).

**indicateAchievementProgress( _string_ name, _int_ current progress, _int_ max progress )**
- Achievement progress, triggers an AchievementProgress callback, that is all.

**getNumAchievements()**
- Get the number of achievements.

**getAchievementAchievedPercent( _string_ name )**
- Returns the percentage of users who have unlocked the specified achievement.

**requestGlobalAchievementPercentages()**
- Asynchronously fetch the data for the percentages.

***

### Utilities

**getCurrentBatteryPower()**
- Get the amount of battery power, clearly for laptops.

**getIPCountry()**
- Get the user's country by IP.

**getSecondsSinceAppActive()**
- Returns seconds since application/game was started.

**getServerRealTime()**
- Get the actual time.

**isOverlayEnabled()**
- Returns true/false if Steam overlay is enabled.

**isSteamRunningInVR()**
- Is Steam running in VR?

**getSteamUILanguage()**
- Get the Steam user interface language.

**getAppID()**
- Get the Steam ID of the running application/game.

**setOverlayNotificationPosition( _int_ pos )**
- Set the position where overlay shows notifications. Accepts integers 0-3 (top left, top right, bottom left, bottom right).

**isSteamInBigPictureMode()**
- Returns true if Steam & the Steam Overlay are running in Big Picture mode.

**startVRDashboard()**
- Ask SteamUI to create and render its OpenVR dashboard.

**getImageRGBA( _int_ image )**
- Gets the image bytes from an image handle.

**getImageSize _(int_ image )**
- Gets the size of a Steam image handle.

***

### Workshop

**downloadItem( _int_ publishedFileID, _bool_ highPriority )**
- Download new or update already installed item. If returns true, wait for DownloadItemResult_t. If item is already installed, then files on disk should not be used until callback received. If item is not subscribed to, it will be cached for some time. If highPriority is set, any other item download will be suspended and this item downloaded ASAP.

**suspendDownloads( _bool_ suspend )**
- SuspendDownloads( true ) will suspend all workshop downloads until SuspendDownloads( false ) is called or the game ends.

**startItemUpdate( _AppId_t_ appID, _int_ publishedFileID )**
- Starts the item update process.

**getItemState( _int_ publishedFileID )**
- Gets the current state of a workshop item on this client.

**createItem( _AppId_t_ appID, _int_ fileType )**
- create new item for this app with no content attached yet.

**setItemTitle( _int_ updateHandle, _string_ title )**
- Sets a new title for an item.

**setItemDescription( _int_ updateHandle, _string_ description )**
- Sets a new description for an item.

**setItemUpdateLanguage( _int_ updateHandle, _string_ language )**
- Sets the language of the title and description that will be set in this item update.

**setItemMetadata( _int_ updateHandle, _string_ metadata )**
- Sets arbitrary metadata for an item. This metadata can be returned from queries without having to download and install the actual content.

**setItemVisibility( _int_ updateHandle, _int_ visibility )**
- Sets the visibility of an item.

**setItemTags( _int_ updateHandle, _string_ stringArray, _int_ stringCount )**
- Sets arbitrary developer specified tags on an item.

**setItemContent( _int_ updateHandle, _string_ contentFolder )**
- Sets the folder that will be stored as the content for an item.

**setItemPreview( _int_ updateHandle, _string_ previewFile )**
- Sets the primary preview image for the item.

**submitItemUpdate( _int_ updateHandle, _string_ changeNote )**
- Uploads the changes made to an item to the Steam Workshop; to be called after setting your changes.