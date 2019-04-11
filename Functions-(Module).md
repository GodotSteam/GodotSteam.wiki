Here is a list of all the functions available in the GodotSteam module. Many will reference appID or steamID. AppID always references to a game, applications, or DLC's ID number in Steam. The steamID, however, can reference a user, lobby session, server, or such.

***

### Basics
**steamInit()**
- Bool - Starts up the Steam API.

**isSteamRunning()**
- Bool - Check if the Steam client is running. Returns 1 if so and 0 if not.

**restartAppIfNecessary( _int_ appID )**
- Bool - Checks if your executable was launched through Steam and relaunches it through Steam if it wasn't.

**run_callbacks()**
- Void - This should be run often; best if called in the _process(delta) function.

***

### Apps
**isSubscribed()**
- Bool - Checks if the active user is subscribed to the current App ID. Returns true/false.

**isLowViolence()**
- Bool - Checks if the license owned by the user provides low violence depots. Returns true/false.

**isCybercafe()**
- Bool - Checks whether the current App ID is for Cyber Cafes. Returns true/false.

**isVACBanned()**
- Bool - Does the user have a VAC ban for this game. Returns true/false.

**getCurrentGameLanguage()**
- String - Get the user's current game language (ie. english, russian, french). Returns two letter country language code.

**getAvailableGameLanguages()**
- String - Gets a comma separated list of the languages the current app supports.

**isSubscribedApp( _int_ value )**
- Bool - Checks ownership of another game related to yours: a demo, etc. Returns true/false.

**isDLCInstalled( _int_ value )**
- Bool - Checks if the user owns a specific DLC and if the DLC is installed. Returns true/false.

**getEarliestPurchaseUnixTime( _int_ value )**
- Int - Returns the Unix time of the purchase of the app.

**isSubscribedFromFreeWeekend()**
- Bool - Checks if the user is subscribed to the current app through a free weekend. Returns true/false.

**getDLCCount()**
- Int - Get the total number of DLC installed for this application/game.

**getDLCDataByIndex()**
- Array - Returns metadata for a DLC by index; contains dictionaries of ID, available or not, and name.

**installDLC( _int_ value )**
- Void - Install control for optional DLC.

**uninstallDLC( _int_ value )**
- Void - Uninstall control for optional DLC.

**getCurrentBetaName()**
- String - Checks if the user is running from a beta branch, and gets the name of the branch if they are.

**markContentCorrupt( _bool_ missingFilesOnly )**
- Bool - Allows you to force verify game content on next launch. Returns true/false depending on success.

**getInstalledDepots( _int_ appID, _int_ depots, _int_ maxDepots )**
- Array - Gets a list of all installed depots for a given App ID in mount order.

**getAppInstallDir( _int_ appID )**
- String - Gets the install folder for a specific AppID.

**isAppInstalled( _int_ appID )**
- Bool - Check if given application/game is installed, not necessarily owned. Returns true/false.

**getAppOwner()**
- Int - Gets the Steam ID of the original owner of the current app. If it's different from the current user then it is borrowed.

**getLaunchQueryParam( _string_ key )**
- String - Gets the associated launch parameter if the game is run via steam://run/<appid>/?param1=value1;param2=value2;param3=value3 etc.

**getDLCDownloadProgress( _int_ appID )**
- Dictionary - Gets the download progress for optional DLC; contains success, downloaded, and total.

**getAppBuildId()**
- Int - Returns the build ID for this application; will change based on backend updates.

**getFileDetails( _string_ filename )**
- Void - Asynchronously retrieves metadata details about a specific file in the depot manifest.

***

### Controller

**activateActionSet( _int_ controllerHandle, _int_ actionSetHandle )**
- Void - Reconfigure the controller to use the specified action set.

**getActionSetHandle( _string_ actionSetName )**
- Int - Lookup the handle for an action set. Returns the handle ID.

**getAnalogActionData( _int_ controllerHandle, _int_ analogActionHandle )**
- Dictionary - Returns the current state of the supplied analog game action; contains mode, x, y, and active.

**getAnalogActionHandle( _string_ actionName )**
- Int - Get the handle of the specified analog action. Returns the handle ID.

**getAnalogActionOrigins _int_ controllerHandle, _int_ actionSetHandle, _int_ analogActionHandle )**
- Array - Get the origin(s) for an analog action within an action.

**getConnectedControllers()**
- Array - Get current controllers handles.

**getControllerForGamepadIndex( _int_ index )**
- Int - Returns the associated controller handle for the specified emulated gamepad.

**getCurrentActionSet( _int_ controllerHandle )**
- Int - Get the currently active action set for the specified controller. Returns the handle ID.

**getDigitalActionData( _int_ controllerHandle, _int_ digitalActionHandle )**
- Dictionary - Returns the current state of the supplied digital game action; contains state and active.

**getDigitalActionHandle( _string_ actionName )**
- Int - Get the handle of the specified digital action. Returns the handle ID.

**getDigitalActionOrigins( _int_ controllerHandle, _int_ actionSetHandle, _int_ digitalActionHandle )**
- Array - Get the origin(s) for an analog action within an action.

**getGamepadIndexForController( _int_ controllerHandle )**
- Int - Returns the associated gamepad index for the specified controller.

**getMotionData( _int_ controllerHandle )**
- Dictionary - Returns raw motion data for the specified controller; contains rotQuatX, rotQuatY, rotQuatZ, rotQuatW, posAccelX, posAccelY, posAccelZ, rotVelX, rotVelY, and rotVelZ.

**init()**
- Bool - Start SteamControllers interface. Returns true/false.

**runFrame()**
- Void - Syncronize controllers.

**showBindingPanel( _int_ controllerHandle )**
- Bool - Invokes the Steam overlay and brings up the binding screen. Returns true/false.

**shutdown()**
- Bool -Stop SteamControllers interface. Returns true/false.

**triggerVibration( _int_ controllerHandle, _int_ leftSpeed, _int_ rightSpeed )**
- Void - Trigger a vibration event on supported controllers.

***

### Friends

**getPersonaName()**
- String - Get the user's Steam username.

**setPersonaName( _string_ name )**
- Void - Sets the player name, stores it on the server and publishes the changes to all friends who are online.

**getPersonaState()**
- Int - Gets the status of the current user.

**getFriendCount()**
- Int - Get the number of friends the user has.

**getFriendByIndex( _int_ friendNum, _int_ friendFlags )**
- Int - Returns the Steam ID of a user.

**getFriendRelationship( _int_ steamID )**
- Int - Returns a relationship to a user.

**getFriendPersonaState( _int_ steamID )**
- Int - Returns the current status of the specified user.

**getFriendPersonaName( _int_ steamID )**
- String - Get the given user's Steam username.

**getFriendGamePlayed( _int_ steamID )**
- Dictionary - If friend is in a valid lobby, it returns a dictionary containing the game ID, IP address, game port, query port, and lobby ID.

**getFriendPersonaNameHistory( _int_ steamID, _int_ nameHistory )**
- String - Accesses old friends names; returns an empty string when there are no more items in the history.

**getFriendSteamLevel( _int_ steamID )**
- Int - Get friend's steam level, obviously.

**getPlayerNickname( _int_ steamID )**
- String - Returns nickname the current user has set for the specified player. Returns NULL if the no nickname has been set for that player.

**hasFriend( _int_ steamID, _int_ friendFlags )**
- Bool - Returns true if the specified user meets any of the criteria specified in iFriendFlags.

**downloadClanActivityCounts( _int_ clanID, _int_ clansToRequest )**
- Void - For clans a user is a member of, they will have reasonably up-to-date information, but for others you'll have to download the info to have the latest.

**getFriendCountFromSource( _int_ clansID )**
- Int - Iterators for getting users in a chat room, lobby, game server or clan.

**getFriendFromSourceByIndex( _int_ sourceID, _int_ friendNum )**
- Int - Returns true if the local user can see that steamIDUser is a member or in steamIDSource.

**isUserInSource( _int_ steamID, _int_ sourceID )**
- Bool - Returns true if the local user can see that steamIDUser is a member or in steamIDSource.

**setInGameVoiceSpeaking( _int_ steamID, _bool_ speaking )**
- Void - User is in a game pressing the talk button (will suppress the microphone for all voice comms from the Steam friends UI).

**activateGameOverlay( _string_ dialog )**
- Void - Activates the overlay with optional dialog to open the following: "Friends", "Community", "Players", "Settings", "OfficialGameGroup", "Stats", "Achievements", "LobbyInvite".

**activateGameOverlayToUser( _string_ url, _int_ steamID )**
- Void - Activates the overlay to the following: "steamid", "chat", "jointrade", "stats", "achievements", "friendadd", "friendremove", "friendrequestaccept", "friendrequestignore".

**activateGameOverlayToWebPage( _string_ url )**
- Void - Activates the overlay with specified web address.

**activateGameOverlayToStore( _int_ appID )**
- Void - Activates the overlay with the application/game Steam store page.

**setPlayedWith( _int_ steamID )**
- Void - Set player as 'Played With' for current game.

**activateGameOverlayInviteDialog( _int_ steamID )**
- Void - Activates game overlay to open the invite dialog. Invitations will be sent for the provided lobby.

**getSmallFriendAvatar( _int_ steamID )**
- Int - Gets the small (32x32) avatar of the current user, which is a handle to be used in GetImageRGBA(), or 0 if none set.

**getMediumFriendAvatar( _int_ steamID )**
- Int - Gets the medium (64x64) avatar of the current user, which is a handle to be used in GetImageRGBA(), or 0 if none set.

**getLargeFriendAvatar( _int_ steamID )**
- Int - Gets the large (184x184) avatar of the current user, which is a handle to be used in GetImageRGBA(), or 0 if none set.

**requestUserInformation( _int_ steamID, _bool_ requireNameOnly )**
- Bool - Requests information about a user - persona name & avatar; if bRequireNameOnly is set, then the avatar of a user isn't downloaded.

**requestClanOfficerList( _int_ clanID )**
- Void - Requests information about a clan officer list; when complete, data is returned in ClanOfficerListResponse_t call result.

**getClanOwner( _int_ clanID )**
- Int - Returns the steamID of the clan owner.

**getClanOfficerCount( _int_ clanID )**
- Int - Returns the number of officers in a clan (including the owner).

**getClanOfficerByIndex( _int_ clanID, _int_ officer )**
- Int - Returns the steamID of a clan officer, by index, of range [0,GetClanOfficerCount).

**getUserRestrictions()**
- Int - If current user is chat restricted, he can't send or receive any text/voice chat messages. The user can't see custom avatars. But the user can be online and send/recv game invites.

**setRichPresence( _string_ key, _string_ value)**
- Bool - Set the game information in Steam; used in 'View Game Info'

**clearRichPresence()**
- Void - Clear the game information in Steam; used in 'View Game Info'.

**getFriendRichPresence( _int_ friendID, _string_ key )**
- String - Get a Rich Presence value from a specified friend (typically only used for debugging).

**getFriendRichPresenceKeyCount( _int_ friendID )**
- Int - Gets the number of Rich Presence keys that are set on the specified user.

**getFriendRichPresenceKeyByIndex( _int_ friendID, _int_ key )**
- String - Returns an empty string ("") if the index is invalid or the specified user has no Rich Presence data available.

**requestFriendRichPresence( _int_ friendID )**
- Void - Requests rich presence for a specific user.

**inviteUserToGame( _int_ steamID, _string_ connectString )**
- Bool - Invite friend to current game/lobby. Returns true/false.

**joinClanChatRoom( _int_ clanID )**
- Void - Allows the user to join Steam group (clan) chats right within the game.

**leaveClanChatRoom( _int_ clanID )**
- Bool - Leaves a Steam group chat that the user has previously entered with JoinClanChatRoom. Returns true/false.

**getClanChatMemberCount( _int_ clanID)**
- Int - Get the number of users in a Steam group chat.

**getChatMemberByIndex( _int_ clanID, _int_ user )**
- Int - Gets the Steam ID at the given index in a Steam group chat.

**sendClanChatMessage( _int_ chatID, _string_ text )**
- Bool - Sends a message to a Steam group chat room. Return true/false depending on success.

**isClanChatAdmin( _int_ chatID, _int_ steamID )**
- Bool - Checks if a user in the Steam group chat room is an admin.

**isClanChatWindowOpenInSteam( _int_ chatID )**
- Bool - Checks if the Steam Group chat room is open in the Steam UI.

**openClanChatWindowInSteam( _int_ chatID )**
- Bool - Opens the specified Steam group chat room in the Steam UI. Returns true/false depending on success.

**closeClanChatWindowInSteam( _int_ chatID )**
- Bool - Closes the specified Steam group chat room in the Steam UI. Returns true/false depending on success.

**setListenForFriendsMessages( _bool_ intercept )**
- Bool - Listens for Steam friends chat messages. Returns true/false if there is a message.

**replyToFriendMessage( _int_ steamID, _string_ message )**
- Bool - Sends a message to a Steam friend. Returns true/false depending on success.

**getFollowerCount( _int_ steamID )**
- Void - Gets the number of users following the specified user.

**isFollowing( _int_ steamID )**
- Void - Checks if the current user is following the specified user.

**enumerateFollowingList( _int_ startIndex )**
- Void - Gets the list of users that the current user is following.

**isClanPublic( _int_ clanID )**
- Bool - Checks if the Steam group is public. Returns true/false.

**isClanOfficialGameGroup( _int_ clanID )**
- Bool - Checks if the Steam group is an official game group/community hub. Returns true/false.

**getRecentPlayers()**
- Array - Get list of players user has recently played game with; contains id, name, time, and status.

**getPlayerAvatar( _int_ size, _int_ steamID )**
- Void - Get player's avatar.

**drawAvatar( _int_ size, _int_ buffer )**
- Image - Draw the given avatar.
- _This has been removed in Godot 3_

**getUserFriendsGroups()**
- Array - Get list of friends groups (tags) the user has created. This is not to be confused with Steam groups. Contains id, name, and members.

**getUserSteamGroups()**
- Array - Get list of user's Steam groups; a mix of different Steamworks API group functions. Contains id, name, and tag.

**getUserSteamFriends()**
- Array - Get a list of user's Steam friends; a mix of different Steamworks API friend functions. Contains id, name, and status.

***

### Matchmaking

**getFavoriteGames()**
- Get an array of the user's favorite game servers.

**addFavoriteGame( _int_ appID, _int_ ip, _int_ port, _int_ queryPort, _int_ flags, _int_ lastPlayed )**
- Adds the game server to the local list; updates the time played of the server if it already exists in the list.

**removeFavoriteGame( _int_ appID, _int_ ip, _int_ port, _int_ queryPort, _int_ flags )**
- Removes the game server from the local storage; returns true if one was removed.

**requestLobbyList()**
- Get a list of relevant lobbies.

**addRequestLobbyListStringFilter( _string_ keyToMatch, _string_ valueToMatch, _int_ comparisonType )**
- Adds a string comparison filter to the next RequestLobbyList call.

**addRequestLobbyListNumericalFilter( _string_ keyToMatch, _int_ valueToMatch, _int_ comparisonType )**
- Adds a numerical comparison filter to the next RequestLobbyList call.

**addRequestLobbyListNearValueFilter( _string_ keyToMatch, _int_ valueToBeCloseTo )**
- Returns results closest to the specified value. Multiple near filters can be added, with early filters taking precedence.

**addRequestLobbyListFilterSlotsAvailable( _int_ slotsAvailable )**
- Returns only lobbies with the specified number of slots available.

**addRequestLobbyListDistanceFilter( _int_ distanceFilter )**
- Sets the distance for which we should search for lobbies (based on users IP address to location map on the Steam backed).

**addRequestLobbyListResultCountFilter( _int_ maxResults )**
- Sets how many results to return, the lower the count the faster it is to download the lobby results & details to the client.

**createLobby( _int_ lobbyType, _int_ maxMembers )**
- Create a lobby on the Steam servers, if private the lobby will not be returned by any RequestLobbyList() call.

**joinLobby( _int_ steamIDLobby )**
- Join an existing lobby.

**leaveLobby( _int_ steamIDLobby )**
- Leave a lobby, this will take effect immediately on the client side, other users will be notified by LobbyChatUpdate_t callback.

**inviteUserToLobby( _int_ steamIDLobby, _int_ steamIDInvitee )**
- Invite another user to the lobby, the target user will receive a LobbyInvite_t callback, will return true if the invite is successfully sent, whether or not the target responds.

**getNumLobbyMembers( _int_ steamIDLobby )**
- Lobby iteration, for viewing details of users in a lobby.

**getLobbyMemberByIndex( _int_ steamIDLobby, _int_ member )**
- Returns the CSteamID of a user in the lobby.

**getLobbyData( _int_ steamIDLobby, _string_ key )**
- Get data associated with this lobby.

**setLobbyData( _int_ steamIDLobby, _string_ key, _string_ value )**
- Sets a key/value pair in the lobby metadata.

**getLobbyDataByIndex( _int_ steamIDLobby )**
- Get lobby data by the lobby's ID

**deleteLobbyData( _int_ steamIDLobby, _string_ key )**
- Removes a metadata key from the lobby.

**getLobbyMemberData( _int_ steamIDLobby, _int_ steamIDUser, _string_ key )**
- Gets per-user metadata for someone in this lobby.

**setLobbyMemberData( _int_ steamIDLobby, _string_ key, _string_ value )**
- Sets per-user metadata (for the local user implicitly).

**sendLobbyChatMsg( _int_ steamIDLobby, _string_ messageBody )**
- Broadcasts a chat message to the all the users in the lobby.

**requestLobbyData( _int_ steamIDLobby )**
- Refreshes metadata for a lobby you're not necessarily in right now.

**setLobbyGameServer( _int_ steamIDLobby, _string_ serverIP, _int_ serverPort, _int_ steamIDGameServer )**
- Sets the game server associated with the lobby.

**getLobbyGameServer( _int_ steamIDLobby )**
- Returns the details of a game server set in a lobby - returns false if there is no game server set, or that lobby doesn't exist.

**setLobbyMemberLimit( _int_ steamIDLobby, _int_ maxMembers )**
- Set the limit on the # of users who can join the lobby.

**getLobbyMemberLimit( _int_ steamIDLobby )**
- Returns the current limit on the # of users who can join the lobby; returns 0 if no limit is defined.

**setLobbyType( _int_ steamIDLobby, _int_ eLobbyType )**
- Updates which type of lobby it is.

**setLobbyJoinable( _int_ steamIDLobby, _bool_ joinable )**
- Sets whether or not a lobby is joinable - defaults to true for a new lobby.

**getLobbyOwner( _int_ steamIDLobby )**
- Returns the current lobby owner.

**setLobbyOwner( _int_ steamIDLobby, _int_ steamIDNewOwner )**
- Changes who the lobby owner is.

**setLinkedLobby( _int_ steamIDLobby, _int_ steamIDLobbyDependent )**
- Link two lobbies for the purposes of checking player compatibility.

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

### Networking

**acceptP2PSessionWithUser( _int_ steamIDRemote )**
- This allows the game to specify accept an incoming packet.

**allowP2PPacketRelay( _bool_ allow )**
- Allow or disallow P2P connections to fall back to being relayed through the Steam servers if a direct connection or NAT-traversal cannot be established.

**closeP2PChannelWithUser( _int_ steamIDRemote, _int_ channel )**
- Closes a P2P channel when you're done talking to a user on the specific channel.

**closeP2PSessionWithUser( _int_ steamIDRemote )**
- This should be called when you're done communicating with a user, as this will free up all of the resources allocated for the connection under-the-hood.

**getP2PSessionState( _int_ steamIDRemote )**
- Fills out a P2PSessionState_t structure with details about the connection like whether or not there is an active connection.

**getAvailableP2PPacketSize( _int_ channel )**
- Calls IsP2PPacketAvailable() under the hood, returns the size of the available packet or zero if there is no such packet.

**readP2PPacket( _int_ packet, _int_ channel )**
- Reads in a packet that has been sent from another user via SendP2PPacket.

**sendP2PPacket( _int_ steamIDRemote, _PoolByteArray_ data, _int_ sendType, _int_ channel )**
- Sends a P2P packet to the specified user.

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
- Dictionary with success (true/false) and if the achievement was earned (true/false). Must be name given in Steamworks backend.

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