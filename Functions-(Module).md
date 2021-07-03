Here is a list of all the functions available in the GodotSteam module. Many will reference appID or steamID. AppID always references a game, application, or DLC's ID number in Steam. The steamID, however, can reference a user, lobby session, server, or such.

***

### Basics

**steamInit()**
- Starts up the Steam API.
- DICTIONARY; returns a dictionary with an INT 'status' key and a STRING 'verbal' key that is a verbose explanation of the status.
- This will also return a lot of information about connecting to Steam, mostly useless.

**isSteamRunning()**
- Check if the Steam client is running. Returns 1 if so and 0 if not.
- BOOL; returns true or false.

**restartAppIfNecessary( _int_ appID )**
- Checks if your executable was launched through Steam and relaunches it through Steam if it wasn't.
- BOOL; returns true or false.

**run_callbacks()**
- This should be run often; best if called in the _process(delta) function.
- VOID.

***

### Apps

**isSubscribed()**
- Checks if the active user is subscribed to the current App ID.
- BOOL; returns true or false.

**isLowViolence()**
- Checks if the license owned by the user provides low violence depots.
- BOOL; returns true or false.

**isCybercafe()**
- Checks whether the current App ID is for Cyber Cafes.
- BOOL; returns true or false.

**isVACBanned()**
- Does the user have a VAC ban for this game.
- BOOL; returns true or false.

**getCurrentGameLanguage()**
- Get the user's current game language (ie. english, russian, french).
- STRING; returns two- letter country language code.

**getAvailableGameLanguages()**
- Get a list of the languages the current app supports.
- STRING; returns comma- separated list of two- letter country language codes.

**isSubscribedApp( _int_ value )**
- Checks ownership of another game related to yours: a demo, etc.
- BOOL; returns true or false.

**isDLCInstalled( _int_ value )**
- Checks if the user owns a specific DLC and if the DLC is installed.
- BOOL; returns true or false.

**getEarliestPurchaseUnixTime( _int_ value )**
- Get the datetime of the purchase of the app.
- INT; returns the Unix timestamp.

**isSubscribedFromFreeWeekend()**
- Checks if the user is subscribed to the current app through a free weekend.
- BOOL; returns true or false.

**getDLCCount()**
- Get the total number of DLC installed for this application/game.
- INT.

**getDLCDataByIndex()**
- Get metadata for a DLC, by index.
- ARRAY; returns an array of dictionaries with ID, available or not, and name.

**installDLC( _int_ value )**
- Install control for optional DLC.
- VOID; triggers **_dlc_installed** callback.

**uninstallDLC( _int_ value )**
- Uninstall control for optional DLC.
- VOID.

**getCurrentBetaName()**
- Checks if the user is running from a beta branch, and gets the name of the branch if they are.
- STRING.

**markContentCorrupt( _bool_ missingFilesOnly )**
- Allows you to force verify game content on next launch. Returns true/false depending on success.
- BOOL; returns true or false.

**getInstalledDepots( _int_ appID, _int_ depots, _int_ maxDepots )**
- Gets a list of all installed depots for a given App ID.
- ARRAY; returns the app ID's 

**getAppInstallDir( _int_ appID )**
- Gets the install folder for a specific AppID.
- STRING.

**isAppInstalled( _int_ appID )**
- Check if given application/game is installed, not necessarily owned.
- BOOL; returns true or false.

**getAppOwner()**
- Gets the Steam ID of the original owner of the current app. If it's different from the current user then it is borrowed.
- INT.

**getLaunchQueryParam( _string_ key )**
- Gets the associated launch parameter if the game is run via steam://run//?param1=value1;param2=value2;param3=value3 etc.
- STRING.

**getDLCDownloadProgress( _int_ appID )**
- Gets the download progress for optional DLC.
- DICTIONARY; returns success, downloaded, and total.

**getAppBuildId()**
- Gets the build ID for this application; will change based on backend updates.
- INT.

**getFileDetails( _string_ filename )**
- Asynchronously retrieves metadata details about a specific file in the depot manifest.
- VOID; triggers **_file_details_result** callback.

***

### Controller

**activateActionSet( _int_ controllerHandle, _int_ actionSetHandle )**
- Reconfigure the controller to use the specified action set.
- VOID.

**getActionSetHandle( _string_ actionSetName )**
- Lookup the handle for an action set.
- INT; returns the handle ID.

**getAnalogActionData( _int_ controllerHandle, _int_ analogActionHandle )**
- Gets the current state of the supplied analog game action.
- DICTIONARY; returns mode, x, y, and active.

**getAnalogActionHandle( _string_ actionName )**
- Get the handle of the specified analog action.
- INT; returns the handle ID.

**getAnalogActionOrigins( _int_ controllerHandle, _int_ actionSetHandle, _int_ analogActionHandle )**
- Get the origin(s) for an analog action within an action.
- ARRAY; returns handle IDs.

**getConnectedControllers()**
- Get current controllers handles.
- ARRAY; returns handle IDs.

**getControllerForGamepadIndex( _int_ index )**
- Get the associated controller handle for the specified emulated gamepad.
- INT; returns the handle ID.

**getCurrentActionSet( _int_ controllerHandle )**
- Get the currently active action set for the specified controller.
- INT; returns the handle ID.

**getDigitalActionData( _int_ controllerHandle, _int_ digitalActionHandle )**
- Gets the current state of the supplied digital game action.
- DICTIONARY; contains state and active.

**getDigitalActionHandle( _string_ actionName )**
- Get the handle of the specified digital action
- INT; returns the handle ID.

**getDigitalActionOrigins( _int_ controllerHandle, _int_ actionSetHandle, _int_ digitalActionHandle )**
- Get the origin(s) for an analog action within an action.
- ARRAY; returns handle IDs.

**getGamepadIndexForController( _int_ controllerHandle )**
- Get the associated gamepad index for the specified controller.
- INT.

**getMotionData( _int_ controllerHandle )**
- Get raw motion data for the specified controller.
- DICTIONARY; contains rotQuatX, rotQuatY, rotQuatZ, rotQuatW, posAccelX, posAccelY, posAccelZ, rotVelX, rotVelY, and rotVelZ.

**init()**
- Start SteamControllers interface.
- BOOL; returns true or false.

**runFrame()**
- Syncronize controllers.
- VOID.

**showBindingPanel( _int_ controllerHandle )**
- Invokes the Steam overlay and brings up the binding screen.
- BOOL; returns true or false.

**shutdown()**
- Stop SteamControllers interface.
- BOOL; returns true or false.

**triggerVibration( _int_ controllerHandle, _int_ leftSpeed, _int_ rightSpeed )**
- Trigger a vibration event on supported controllers.
- VOID.

***

### Friends

**getPersonaName()**
- Get the user's Steam username.
- STRING.

**setPersonaName( _string_ name )**
- Sets the player name, stores it on the server and publishes the changes to all friends who are online.
- VOID; triggers **_name_changed** callback.

**getPersonaState()**
- Gets the status of the current user.
- INT; should be one of the following:
	- 0 -  Offline
	- 1 -  Online
	- 2 -  Busy
	- 3 -  Away
	- 4 -  Snooze
	- 5 -  Looking For Trade
	- 6 -  Looking for Play

**getFriendCount()**
- Get the number of friends the user has.
- INT.

**getFriendByIndex( _int_ friendNum, _int_ friendFlags )**
- Get the Steam ID of a user.
- INT.

**getFriendRelationship( _int_ steamID )**
- Returns a relationship to a user.
- INT; should be one of the following:
	- 0 -  None
	- 1 -  Blocked
	- 2 -  Request Recipient
	- 3 -  Friend
	- 4 -  Request Initiator
	- 5 -  Ignored
	- 6 -  Ignored Friend
	- 7 -  Suggested
	- 8 -  Max	

**getFriendPersonaState( _int_ steamID )**
- Returns the current status of the specified user.
- INT; should be one of the following:
	- 0 -  Offline
	- 1 -  Online
	- 2 -  Busy
	- 3 -  Away
	- 4 -  Snooze
	- 5 -  Looking For Trade
	- 6 -  Looking for Play

**getFriendPersonaName( _int_ steamID )**
- Get the given user's Steam username.
- STRING.

**getFriendGamePlayed( _int_ steamID )**
- Gets the details of a friend playing a joinable game.
- DICTIONARY; if friend is in a valid lobby, it returns a dictionary containing the game ID, IP address, game port, query port, and lobby ID.

**getFriendPersonaNameHistory( _int_ steamID, _int_ nameHistory )**
- Accesses old friends names; returns an empty _string_ when there are no more items in the history.
- STRING.

**getFriendSteamLevel( _int_ steamID )**
- Get friend's steam level, obviously.
- INT.

**getPlayerNickname( _int_ steamID )**
- Returns nickname the current user has set for the specified player. Returns NULL if the no nickname has been set for that player.
- STRING.

**hasFriend( _int_ steamID, _int_ friendFlags )**
- Returns true if the specified user meets any of the criteria specified in friendFlags:
	- 0x00 -  None
	- 0x01 -  Blocked
	- 0x02 -  Friendship Requested
	- 0x04 -  Immediate
	- 0x08 -  Clan Member
	- 0x10 -  On Game Server
	- 0x80 -  Requesting Friendship
	- 0x100 -  Requesting Info
	- 0x200 -  Ignored
	- 0x400 -  Ignored Friend
	- 0x0000 -  Chat Member
	- 0xFFFF -  All
- BOOL; return true or false.

**downloadClanActivityCounts( _int_ clanID, _int_ clansToRequest )**
- For clans a user is a member of, they will have reasonably up- to- date information, but for others you'll have to download the info to have the latest.
- VOID; triggers **_clan_activity_downloaded** callback.

**getFriendCountFromSource( _int_ sourceID )**
- Iterator for getting users in a chat room, lobby, game server or clan. The clansID can actually be the Steam ID of a group, game server, lobby, or chat room.
- INT.

**getFriendFromSourceByIndex( _int_ sourceID, _int_ friendNum )**
- Same as getFriendCountFromSource except it requires a specific number for iteration.
- INT.

**isUserInSource( _int_ steamID, _int_ sourceID )**
- Find out if the local user can see that steamIDUser is a member or in steamIDSource.
- BOOL; returns true or false.

**setInGameVoiceSpeaking( _int_ steamID, _bool_ speaking )**
- User is in a game pressing the talk button (will suppress the microphone for all voice comms from the Steam friends UI).
- VOID.

**activateGameOverlay( _string_ dialog )**
- Activates the overlay with optional dialog to open the following: "Friends", "Community", "Players", "Settings", "OfficialGameGroup", "Stats", "Achievements", "LobbyInvite".
- VOID.

**activateGameOverlayToUser( _string_ url, _int_ steamID )**
- Activates the overlay to the following: "steamid", "chat", "jointrade", "stats", "achievements", "friendadd", "friendremove", "friendrequestaccept", "friendrequestignore".
- VOID.

**activateGameOverlayToWebPage( _string_ url )**
- Activates the overlay with specified web address.
- VOID.

**activateGameOverlayToStore( _int_ appID )**
- Activates the overlay with the application/game Steam store page.
- VOID.

**setPlayedWith( _int_ steamID )**
- Set player as 'Played With' for current game.
- VOID.

**activateGameOverlayInviteDialog( _int_ steamID )**
- Activates game overlay to open the invite dialog. Invitations will be sent for the provided lobby.
- VOID.

**getSmallFriendAvatar( _int_ steamID )**
- Gets the small (32x32) avatar of the current user, which is a handle to be used in GetImageRGBA(), or 0 if none set.
- INT.

**getMediumFriendAvatar( _int_ steamID )**
- Gets the medium (64x64) avatar of the current user, which is a handle to be used in GetImageRGBA(), or 0 if none set.
- INT.

**getLargeFriendAvatar( _int_ steamID )**
- Gets the large (184x184) avatar of the current user, which is a handle to be used in GetImageRGBA(), or 0 if none set.
- INT.

**requestUserInformation( _int_ steamID, _bool_ requireNameOnly )**
- Requests information about a user, basically the persona name and avatar. If requireNameOnly is set, then the avatar of a user isn't downloaded.
- BOOL; returns true or false. Should trigger a callback, but currently does not.

**requestClanOfficerList( _int_ clanID )**
- Requests information about a clan officer list; when complete, data is returned in ClanOfficerListResponse_t call result.
- VOID; triggers **_request_clan_officer_list** callback.

**getClanOwner( _int_ clanID )**
- Get the steamID of the clan owner.
- INT.

**getClanOfficerCount( _int_ clanID )**
- Returns the number of officers in a clan (including the owner).
- INT.

**getClanOfficerByIndex( _int_ clanID, _int_ officer )**
- Returns the steamID of a clan officer, by index, of range [0, GetClanOfficerCount).
- INT.

**getUserRestrictions()**
- If current user is chat restricted, they can't send or receive any text or voice chat messages. The user can't see custom avatars. But the user can be online and send or receive game invites. A chat restricted user cannot add friends or join any groups.
- INT; it should be one of the following:
	- 0 -  None
	- 1 -  Unknown
	- 2 -  Any Chat
	- 4 -  Voice Chat
	- 8 -  Group Chat
	- 16 -  Rating
	- 32 -  Game Invites
	- 64 -  Trading

**setRichPresence( _string_ key, _string_ value)**
- Set the game information in Steam; used in 'View Game Info'.
- BOOL; returns true or false.

**clearRichPresence()**
- Clear the game information in Steam; used in 'View Game Info'.
- VOID.

**getFriendRichPresence( _int_ friendID, _string_ key )**
- Get a Rich Presence value from a specified friend (typically only used for debugging).
- STRING.

**getFriendRichPresenceKeyCount( _int_ friendID )**
- Gets the number of Rich Presence keys that are set on the specified user.
- INT.

**getFriendRichPresenceKeyByIndex( _int_ friendID, _int_ key )**
- Gets an empty _string_ ("") if the index is invalid or the specified user has no Rich Presence data available.
- STRING.

**requestFriendRichPresence( _int_ friendID )**
- Requests rich presence for a specific user.
- VOID.

**inviteUserToGame( _int_ steamID, _string_ connectString )**
- Invite friend to current game/lobby.
- BOOL; returns true or false.

**joinClanChatRoom( _int_ clanID )**
- Allows the user to join Steam group (clan) chats right within the game.
- VOID; triggers **_join_clan_chat_complete**

**leaveClanChatRoom( _int_ clanID )**
- Leaves a Steam group chat that the user has previously entered with JoinClanChatRoom.
- BOOL; returns true or false.

**getClanChatMemberCount( _int_ clanID )**
- Get the number of users in a Steam group chat.
- INT.

**getChatMemberByIndex( _int_ clanID, _int_ user )**
- Gets the Steam ID at the given index in a Steam group chat.
- INT.

**sendClanChatMessage( _int_ chatID, _string_ text )**
- Sends a message to a Steam group chat room.
- BOOL; returns true or false.

**isClanChatAdmin( _int_ chatID, _int_ steamID )**
- Checks if a user in the Steam group chat room is an admin.
- BOOL; returns true or false. 

**isClanChatWindowOpenInSteam( _int_ chatID )**
- Checks if the Steam Group chat room is open in the Steam UI.
- BOOL; returns true or false. 

**openClanChatWindowInSteam( _int_ chatID )**
- Opens the specified Steam group chat room in the Steam UI.
- BOOL; returns true or false. 

**closeClanChatWindowInSteam( _int_ chatID )**
- Closes the specified Steam group chat room in the Steam UI.
- BOOL; returns true or false. 

**setListenForFriendsMessages( _bool_ intercept )**
- Listens for Steam friends chat messages.
- BOOL; returns true or false.

**replyToFriendMessage( _int_ steamID, _string_ message )**
- Sends a message to a Steam friend.
- BOOL; returns true or false. 

**getFollowerCount( _int_ steamID )**
- Gets the number of users following the specified user.
- VOID; triggers **_get_follower_count** callback.

**isFollowing( _int_ steamID )**
- Checks if the current user is following the specified user.
- VOID; triggers **_is_following** callback.

**enumerateFollowingList( _int_ startIndex )**
- Gets the list of users that the current user is following.
- VOID; triggers **_enumerate_following_list**

**isClanPublic( _int_ clanID )**
- Checks if the Steam group is public.
- BOOL; returns true or false.

**isClanOfficialGameGroup( _int_ clanID )**
- Checks if the Steam group is an official game group/community hub.
- BOOL; returns true or false.

**getRecentPlayers()**
- Get list of players user has recently played game with.
- ARRAY; returns a list of dictionaries, each containing Steam ID, name, time, and status.

**getPlayerAvatar( _int_ size, _int_ steamID )**
- Get player's avatar.
- VOID; triggers **_avatar_loaded** callback.

**drawAvatar( _int_ size, _int_ buffer )**
- Draw the given avatar.
- IMAGE; currently does not work in Godot 3 due to changes.

**getUserFriendsGroups()**
- Get list of friends groups (tags) the user has created. This is not to be confused with Steam groups.
- ARRAY; returns a list of dictionaries, each  containing Steam ID, name, and members.

**getUserSteamGroups()**
- Get list of user's Steam groups; a mix of different Steamworks API group functions.
- ARRAY; returns a list of dictionaries, each  containing Steam ID, name, and tag.

**getUserSteamFriends()**
- Get a list of user's Steam friends; a mix of different Steamworks API friend functions.
- ARRAY; returns a list of dictionaries, each containing Steam ID, name, and status.

***

### Matchmaking

**getFavoriteGames()**
- Get an array of the user's favorite game servers.
- ARRAY; returns a list of dictionaries, each containing IP address, port, query port, flags, and last played.

**addFavoriteGame( _int_ appID, _int_ ip, _int_ port, _int_ queryPort, _int_ flags, _int_ lastPlayed )**
- Adds the game server to the local list; updates the time played of the server if it already exists in the list.
- INT; not currently functional.

**removeFavoriteGame( _int_ appID, _int_ ip, _int_ port, _int_ queryPort, _int_ flags )**
- Removes the game server from the local storage.
- BOOL; returns true if it was removed or false if not.

**requestLobbyList()**
- Get a list of relevant lobbies.
- VOID; triggers **_lobby_match_list** callback.

**addRequestLobbyListStringFilter( _string_ keyToMatch, _string_ valueToMatch, _int_ comparisonType )**
- Adds a _string_ comparison filter to the next RequestLobbyList call.
- VOID.

**addRequestLobbyListNumericalFilter( _string_ keyToMatch, _int_ valueToMatch, _int_ comparisonType )**
- Adds a numerical comparison filter to the next RequestLobbyList call.
- VOID.

**addRequestLobbyListNearValueFilter( _string_ keyToMatch, _int_ valueToBeCloseTo )**
- Gets results closest to the specified value. Multiple near filters can be added, with early filters taking precedence.
- VOID.

**addRequestLobbyListFilterSlotsAvailable( _int_ slotsAvailable )**
- Gets only lobbies with the specified number of slots available.
- VOID.

**addRequestLobbyListDistanceFilter( _int_ distanceFilter )**
- Sets the distance for which we should search for lobbies (based on users IP address to location map on the Steam backed).
- VOID.

**addRequestLobbyListResultCountFilter( _int_ maxResults )**
- Sets how many results to return, the lower the count the faster it is to download the lobby results & details to the client.
- VOID.

**createLobby( _int_ lobbyType, _int_ maxMembers )**
- Create a lobby on the Steam servers, if private the lobby will not be returned by any RequestLobbyList() call.
- VOID; triggers **_lobby_created** callback.

**joinLobby( _int_ steamIDLobby )**
- Join an existing lobby.
- VOID; triggers **_lobby_joined** callback for other users.

**leaveLobby( _int_ steamIDLobby )**
- Leave a lobby, this will take effect immediately on the client side, other users will be notified by callback.
- VOID; callback has not been enabled yet.

**inviteUserToLobby( _int_ steamIDLobby, _int_ steamIDInvitee )**
- Invite another user to the lobby. The target user will receive a **_lobby_invite** callback.</
- BOOL; returns true if the invite is successfully sent, whether or not the target responds.

**getNumLobbyMembers( _int_ steamIDLobby )**
- Lobby iteration; for viewing details of users in a lobby.
- INT.

**getLobbyMemberByIndex( _int_ steamIDLobby, _int_ member )**
- Gets the Steam ID of a user in the lobby.
- INT.

**getLobbyData( _int_ steamIDLobby, _string_ key )**
- Get data associated with this lobby.
- STRING.

**setLobbyData( _int_ steamIDLobby, _string_ key, _string_ value )**
- Sets a key/value pair in the lobby metadata.
- BOOL; returns true or false.

**getLobbyDataByIndex( _int_ steamIDLobby )**
- Get lobby data by the lobby's ID.
- DICTIONARY; contains the count, key, and value.

**deleteLobbyData( _int_ steamIDLobby, _string_ key )**
- Removes a metadata key from the lobby.
- BOOL: returns true or false.

**getLobbyMemberData( _int_ steamIDLobby, _int_ steamIDUser, _string_ key )**
- Gets per- user metadata for someone in this lobby.
- STRING.

**setLobbyMemberData( _int_ steamIDLobby, _string_ key, _string_ value )**
- Sets per- user metadata (for the local user implicitly).
- VOID.

**sendLobbyChatMsg( _int_ steamIDLobby, _string_ messageBody )**
- Broadcasts a chat message to the all the users in the lobby. Those users should receive a **_lobby_Message** callback.
- BOOL; returns true if sent successfully or false.

**requestLobbyData( _int_ steamIDLobby )**
- Refreshes metadata for a lobby you're not necessarily in right now.
- BOOL; returns true or false.

**setLobbyGameServer( _int_ steamIDLobby, _string_ serverIP, _int_ serverPort, _int_ steamIDGameServer )**
- Sets the game server associated with the lobby.
- VOID; triggers **_lobby_game_created** callback.

**getLobbyGameServer( _int_ steamIDLobby )**
- Gets the details of a game server set in a lobby.
- DICTIONARY; returns false if there is no game server set or that lobby doesn't exist. Otherwise it returns the lobby's Steam ID, IP address, and port.

**setLobbyMemberLimit( _int_ steamIDLobby, _int_ maxMembers )**
- Set the limit on the number of users who can join the lobby.
- BOOL; returns true or false.

**getLobbyMemberLimit( _int_ steamIDLobby )**
- Returns the current limit on the # of users who can join the lobby.
- INT; returns 0 if no limit is defined.

**setLobbyType( _int_ steamIDLobby, _int_ eLobbyType )**
- Updates which type of lobby it is.
- BOOL; returns true or false.

**setLobbyJoinable( _int_ steamIDLobby, _bool_ joinable )**
- Sets whether or not a lobby is joinable; defaults to true for a new lobby.
- BOOL; returns true or false.

**getLobbyOwner( _int_ steamIDLobby )**
- Get the current lobby owner.
- INT; returns owner's Steam ID.

**setLobbyOwner( _int_ steamIDLobby, _int_ steamIDNewOwner )**
- Changes who the lobby owner is.
- BOOL; returns true or false depending on success.

**setLinkedLobby( _int_ steamIDLobby, _int_ steamIDLobbyDependent )**
- Link two lobbies for the purposes of checking player compatibility.
- BOOL; returns true or false.

***

### Music

**musicIsEnabled()**
- Is Steam music enabled?
- BOOL; returns true or false.

**musicIsPlaying()**
- Is Steam music playing something?
- BOOL; returns true or false.

**musicGetVolume()**
- Get the volume level of the music.
- FLOAT.

**musicPause()**
- Pause whatever Steam music is playing.
- VOID.

**musicPlay()**
- Play current track/album.
- VOID.

**musicPlayNext()**
- Play next track/album.
- VOID.

**musicPlayPrev()**
- Play previous track/album.
- VOID.

**musicSetVolume( _float_ value )**
- Set the volume of Steam music. Must pass a float between 0.0 and 1.0.
- VOID.

***

### Networking

**acceptP2PSessionWithUser( _int_ steamIDRemote )**
- This allows the game to specify accept an incoming packet.
- BOOL; returns true or false.

**allowP2PPacketRelay( _bool_ allow )**
- Allow or disallow P2P connections to fall back to being relayed through the Steam servers if a direct connection or NAT- traversal cannot be established.
- BOOL; returns true or false.

**closeP2PChannelWithUser( _int_ steamIDRemote, _int_ channel )**
- Closes a P2P channel when you're done talking to a user on the specific channel.
- BOOL; returns true or false.

**closeP2PSessionWithUser( _int_ steamIDRemote )**
- This should be called when you're done communicating with a user, as this will free up all of the resources allocated for the connection under- the- hood.
- BOOL; returns true or false.

**getP2PSessionState( _int_ steamIDRemote )**
- Fills out a P2PSessionState_t structure with details about the connection like whether or not there is an active connection.
- DICTIONARY; returns false if there is no P2P session active. Otherwise it contains a connection active bool, connecting bool (if trying to establish a connection), a session, whether it is using a relay, bytes queued for sending, packets queued for sending, the remote IP, and the remote port.  

**getAvailableP2PPacketSize( _int_ channel )**
- Calls IsP2PPacketAvailable() under the hood, returns the size of the available packet or zero if there is no such packet.
- INT.

**readP2PPacket( _int_ packet, _int_ channel )**
- Reads in a packet that has been sent from another user via SendP2PPacket.
- DICTIONARY; returns empty if there was an error. Otherwise contains the packet data and the user's Steam ID.

**sendP2PPacket( _int_ steamIDRemote, _array_ data, _int_ sendType, _int_ channel )**
- Sends a P2P packet to the specified user.
- BOOL; returns true or false.

***

### Remote Storage

**fileWrite( _string_ file, void data, _int_ data )**
- Write user file to remote online storage.
- BOOL; returns true or false.

**fileRead( _string_ file, void data, _int_ data to read )**
- Read user file from remote online storage.
- DICTIONARY; returns with a response and data.

**fileForget( _string_ file )**
- Deletes the file from remote storage, but leaves it on the local disk and remains accessible from the API.
- BOOL; returns true if forgotten or false if not.

**fileDelete( _string_ file )**
- Delete user file from remote online storage.
- BOOL; returns true if deleted or false if not.

**fileExists( _string_ file )**
- Check if a remote file exists.
- BOOL; return true if it does or false if it does not.

**filePersisted( _string_ file )**
- Checks if a specific file is persisted in the Steam Cloud. Depreciated: PS3 Only
- BOOL; returns true if it has or false if it has not.

**getFileSize( _string_ file )**
- Get the size of the current file.
- INT; returns the file size in bytes.

**getFileTimestamp( _string_ file )**
- Get the timestamp of when the file was uploaded.
- INT; returns datetime in Unix format.

**getFileCount()**
- Get the number of files saved on Steam Cloud.
- INT; returns the number of files present for the current user, including files in subfolders.

**isCloudEnabledForAccount()**
- Check if Cloud Saves/Storage is enabled for the user's account.
- BOOL; returns true if enabled or false if not.

**isCloudEnabledForApp()**
- Check if Cloud Saves/Storage is enabled for the application.
- BOOL; returns true if enabled or false if not.

**setCloudEnabledForApp( _bool_ enabled )**
- Enable or disable Steam Cloud for this application. This must only ever be called as the direct result of the user explicitly requesting that it's enabled or not. This is typically accomplished with a checkbox within your in- game options.
- BOOL.

**getFileNameAndSize( _int_ file )**
- Gets the file name and size of a file from the index.
- DICTIONARY.

**getQuota()**
- Gets the number of bytes available, and used on the users Steam Cloud storage.
- DICTIONARY; returns the total and used bytes.

**getSyncPlatforms( _string_ file )**
- Obtains the platforms that the specified file will synchronize to.
- INT; should return one of the following:
	- 0 -  None
	- 1<<0 -  Windows
	- 1<<1 -  OSX
	- 1<<2 -  PS3
	- 1<<3 -  Linux
	- 1<<4 -  Reserved
	- 0xffffffff -  All

***

### Screenshots

**hookScreenshots( _bool_ hook )**
- Toggles whether the overlay handles screenshots.
- VOID.

**isScreenshotsHooked()**
- Checks if the app is hooking screenshots.
- BOOL; returns true of false.

**triggerScreenshot()**
- Causes the Steam overlay to take a screenshot.
- VOID.

**writeScreenshot( _array_ data, _int_ width, _int_ height )**
- Writes a screenshot to the user's Steam screenshot library.
- INT; should also trigger **_screenshot_ready** callback.

**addScreenshotToLibrary( _string_ filename, _string_ thumbnail name, _int_ width, _int_ height )**
- Adds a screenshot to the user's Steam screenshot library from disk.
- INT; should also trigger **_screenshot_ready** callback.

**setLocation( _int_ screenshot, _string_ location )**
- Sets optional metadata about a screenshot's location.
- BOOL; returns true or false.

### Users

**getSteamID()**
- Get the user's Steam ID (ID64).
- INT.

**loggedOn()**
- Check if user is logged into Steam currently.
- BOOL; returns true or false.

**getPlayerSteamLevel()**
- Get the user's Steam level.
- INT.

**getUserDataFolder()**
- Get the user's Steam installation path.
- STRING.

**advertiseGame( _string_ server IP, _int_ port )**
- (LEGACY FUNCTION) Set data to be replicated to friends so that they can join your game.
- VOID.

**getGameBadgeLevel( _int_ series, _bool_ foil )**
- Trading Card badges data access, if you only have one set of cards, the series will be 1.
- INT.

**getAuthSessionTicket()**
- Get an authentication ticket.
- INT.

**cancelAuthTicket( _int_ ticket )**
- Cancels an authentication ticket.
- VOID.

**beginAuthSession( _int_ ticket, _int_ steamID )**
- Authenticate the ticket from the entity's Steam ID to be sure it is valid and isn't reused.
- INT.

**endAuthSession(( _int_ steamID )**
- Ends an authentication session.
- VOID.

***

### User Statistics

**attachLeaderboardUGC()**
- Attaches a piece of user generated content the current user's entry on a leaderboard.
- VOID; triggers **_leaderboard_ugc_set** callback.

**clearAchievement( _string_ name )**
- Clears a given achievement.
- BOOL; returns true or false.
**downloadLeaderboardEntries( _int_ start, _int_ end, _int_ type )**
- Request all rows for friends of user.
- VOID; triggers **_leaderboard_scores_downloaded** callback.

**downloadLeaderboardEntriesForUsers( _array_ usersID )**
- Request a maximum of 100 users with only one outstanding call at a time.
- VOID; triggers **_leaderboard_scores_downloaded** callback.

**findLeaderboard( _string_ name )**
- Find a given leaderboard, by name.
- VOID; triggers **_leaderboard_find_result**

**findOrCreateLeaderboard( _string_ name, _int_ sortMethod, _int_ displayType )**
- Gets a leaderboard by name, it will create it if it's not yet created.
- VOID; triggers **_leaderboard_find_result** callback.

**getAchievement( _string_ name )**
- Return true/false if user has given achievement and the bool status of it being achieved or not.
- DICTIONARY; returns a dictionary containing a BOOL success or not and BOOL achieved or not.

**getAchievementAchievedPercent( _string_ name )**
- Returns the percentage of users who have unlocked the specified achievement.
- DICTIONARY; returns a dictionary containing a BOOL of success or not and an INT for the percentage.

**getAchievementAndUnlockTime( _string_ name )**
- Get the achievement status, and the time it was unlocked if unlocked (in seconds since January 1, 19).
- DICTIONARY; returns a dictionary containing a BOOL of success or not, a BOOL of whether it was achieved or not, and an INT of the unlock time in Unix.

**getAchievementDisplayAttribute( _string_ name, _string_ key )**
- Get general attributes for an achievement.
- STRING.

**getAchievementIcon( _string_ name )**
- Gets the icon for an achievement
- VOID; triggers **_user_achievement_icon_fetched** callback.

**getAchievementName( _int_ achievement )**
- Gets the 'API name' for an achievement index.
- STRING.

**getDownloadedLeaderboardEntry( _int_ handle, _int_ entryCount )**
- Once all entries are accessed, the data will be freed up and the handle will become invalid, use this to store it.
- VOID.

**getGlobalStatInt( _string_ name )**
- Gets the lifetime totals for an aggregated stat.
- INT.

**getGlobalStatFloat( _string_ name )**
- Gets the lifetime totals for an aggregated stat.
- FLOAT.

**getGlobalStatIntHistory( _string_ name )**
- Gets the daily history for an aggregated stat.
- INT.

**getGlobalStatFloatHistory( _string_ name )**
- Gets the daily history for an aggregated stat.
- FLOAT.

**getLeaderboardDisplayType()**
- Returns the display type of a leaderboard handle.
- INT.

**getLeaderboardEntryCount()**
- Get the total number of entries in a leaderboard, as of the last request.
- INT.

**getLeaderboardName()**
- Get the name of a leaderboard.
- STRING.

**getLeaderboardSortMethod()**
- Returns the sort order of a leaderboard handle.
- INT.

**getMostAchievedAchievementInfo()**
- Gets the info on the most achieved achievement for the game.
- ARRAY; returns an array of dictionaries with an INT for rank, STRING as name, INT as percent, and BOOl as achieved or not.

**getNumAchievements()**
- Get the number of achievements.
- INT.

**getNumberOfCurrentPlayers()**
-  Get the amount of players currently playing the current game (online + offline).
- VOID; triggers **_number_of_current_players** callback.

**getStatFloat( _string_ name )**
- Get the value of a float statistic.
- FLOAT.

**getStatInt( _string_ name )**
- Get the value of an integer statistic.
- INT.

**getUserAchievement( _int_ steamID, _string_ name )**
- Gets the unlock status of the Achievement.
- DICTIONARY; returns a dictionary with an INT for Steam ID, BOOL for success or not, STRING for name, and BOOL for achieved or not.

**getUserAchievementAndUnlockTime( _int_ steamID, _string_ name )**
- Gets the achievement status, and the time it was unlocked if unlocked.
- DICTIONARY; returns a dictionary with a BOOL for success or not, STRING for name, BOOL for achieved or not, INT for unlocked.

**getUserStatFloat( _int_ steamID, _string_ name )**
- Gets the current value of a float stat for the specified user.
- FLOAT.

**getUserStatInt( _int_ steamID, _string_ name )**
- Gets the current value of an integer stat for the specified user.
- INT.

**indicateAchievementProgress( _string_ name, _int_ currentProgress, _int_ maxProgress )**
- Achievement progress, triggers an AchievementProgress callback, that is all. Calling this with X out of X progress will NOT set the achievement, the game must still do that.
- BOOL; returns true or false.

**requestCurrentStats()**
- Request all statistics and achievements from Steam servers.
- BOOL; returns true or false.

**requestGlobalAchievementPercentages()**
- Asynchronously fetch the data for the percentages.
- VOID; triggers **_global_achievement_percentages_ready** callback.

**requestGlobalStats( _int_ historyDays )**
- Asynchronously fetches global stats data, which is available for stats marked as "aggregated" in the App Admin panel of the Steamworks website.  The limit is 60.
- VOID; triggers **_global_stats_received** callback.

**requestUserStats( _int_ steamID )**
- Asynchronously downloads stats and achievements for the specified user from the server.
- VOID; triggers **_user_stats_received** callback.

**resetAllStats( _bool_ achievementsToo )**
- Reset all Steam statistics; optional to reset achievements.
- BOOL; returns true or false.

**setAchievement( _string_ name )**
- Set a given achievement.
- BOOL; returns true or false.

**setLeaderboardDetailsMax( _int_ max )**
- Set the maximum number of details to return for leaderboard entries.
- INT; returns the newly set leaderboard details max.

**setStatFloat( _string_ name, _float_ value )**
- Set a float statistic.
- BOOL; returns true or false.

**setStatInt( _string_ name, _int_ value )**
- Set an integer statistic.
- BOOL; returns true or false.

**storeStats()**
- Store all statistics, and achievements, on Steam servers; must be called to "pop" achievements.
- BOOL; returns true or false.

**updateAvgRateStat( _string_ name, _float_ thisSession, _double_ sessionLength )**
- Updates an AVGRATE stat with new values.
- BOOL; returns true or false.

**uploadLeaderboardScore( _int_ score, _bool_ keepBest, _array_ details )**
- Upload a leaderboard score for the user.
- VOID; triggers **_leaderboard_score_uploaded** callback.

**getLeaderboardHandle()**
- Get the currently used leaderboard handle.
- INT.

**getLeaderboardEntries()**
- Get the currently used leaderboard entries.
- ARRAY.

**setLeaderboardDetailsMax( _int_ detailsMax )**
- Set the max leaderboard details.
- VOID.

***

### Utilities

**overlayNeedsPresent()**
- Checks if the Overlay needs a present. Only required if using event driven render updates.
- BOOL; returns true or false.

**getAppID()**
- Get the Steam ID of the running application/game.
- INT.

**getCurrentBatteryPower()**
- Get the amount of battery power, clearly for laptops.
- INT.

**getImageRGBA( _int_ image )**
- Gets the image bytes from an image handle.
- DICTIONARY; returns the buffer.

**getImageSize ( _int_ image )**
- Gets the size of a Steam image handle.
- DICTIONARY; returns the width and height.

**getIPCCallCount**
- Returns the number of IPC calls made since the last time this function was called.
- INT.

**getIPCountry()**
- Get the user's country by IP.
- STRING.

**getSecondsSinceAppActive()**
- Time since application/game was started.
- INT; returns time in seconds.

**getSecondsSinceComputerActive()**
- Time since the user last moved the mouse.
- INT; returns time in seconds.

**getServerRealTime()**
- Get the actual time.
- INT; returns UNIX time from Steam servers.

**getSteamUILanguage()**
- Get the Steam user interface language.
- STRING; should return two- letter language code.

**isOverlayEnabled()**
- Check if Steam overlay is enabled.
- BOOL; returns true or false.

**isSteamInBigPictureMode()**
- Returns true if Steam and the Steam Overlay are running in Big Picture mode.
- BOOL.

**isSteamRunningInVR()**
- Is Steam running in VR?
- BOOL; returns true or false.

**isVRHeadsetStreamingEnabled**
- Checks if the HMD view will be streamed via Steam In- Home Streaming.
- BOOL; returns true or false.

**setOverlayNotificationInset( _int_ horizontal, _int_ vertical )**
- Sets the inset of the overlay notification from the corner specified by SetOverlayNotificationPosition. Integer should be number of pixels.
- VOID.

**setOverlayNotificationPosition( _int_ pos )**
- Set the position where overlay shows notifications. Accepts the following integer inputs:
	- 0 -  Top Left
	- 1 -  Top Right
	- 2 -  Bottom Left
	- 3 -  Bottom Right
- VOID.

**setVRHeadsetStreamingEnabled()**
- Set whether the HMD content will be streamed via Steam In- Home Streaming.
- VOID.

**showGamepadTextInput( _int_ inputMode, _int_ lineInputMode, _string_ description, _int_ maxText, _string_presetText )**
- Activates the Big Picture text input dialog which only supports gamepad input.
- BOOL; returns true or false if activated correctly.

**startVRDashboard()**
- Ask SteamUI to create and render its OpenVR dashboard.
- VOID.

***

### UGC / Workshop

**downloadItem( _int_ publishedFileID, _bool_ highPriority )**
- Download new or update already installed item. If returns true, wait for DownloadItemResult_t. If item is already installed, then files on disk should not be used until callback received. If item is not subscribed to, it will be cached for some time. If highPriority is set, any other item download will be suspended and this item downloaded ASAP.
- BOOL.

**suspendDownloads( _bool_ suspend )**
- SuspendDownloads( true ) will suspend all workshop downloads until SuspendDownloads( false ) is called or the game ends.
- VOID.

**startItemUpdate( _int_ appID, _int_ publishedFileID )**
- Starts the item update process.
- INT; returns an update handle.

**getItemState( _int_ publishedFileID )**
- Gets the current state of a workshop item on this client.
- INT; should return one of the following:
	- 0 -  None
	- 1 -  Subscribed
	- 2 -  Legacy
	- 4 -  Installed
	- 8 -  Update
	- 16 -  Downloading
	- 32 -  Pending

**getItemUpdateProgress( _int_ handle )**
- Gets the progress of an item update.
- DICTIONARY; contains the status, bytes processed, and bytes total.

**createItem( _int_ appID, _int_ fileType )**
- Create new item for this app with no content attached yet.
- VOID; triggers **_workshop_item_created** callback.

**setItemTitle( _int_ updateHandle, _string_ title )**
- Sets a new title for an item.
- BOOL; returns true if succesful or false if not.

**setItemDescription( _int_ updateHandle, _string_ description )**
- Sets a new description for an item.
- BOOL; returns true if succesful or false if not.

**setItemUpdateLanguage( _int_ updateHandle, _string_ language )**
- Sets the language of the title and description that will be set in this item update.
- BOOL; returns true if succesful or false if not.

**setItemMetadata( _int_ updateHandle, _string_ metadata )**
- Sets arbitrary metadata for an item. This metadata can be returned from queries without having to download and install the actual content.
- BOOL; returns true if succesful or false if not.

**setItemVisibility( _int_ updateHandle, _int_ visibility )**
- Sets the visibility of an item.
- BOOL; returns true if succesful or false if not.

**setItemTags( _int_ updateHandle, _string_ stringArray, _int_ stringCount )**
- Sets arbitrary developer specified tags on an item.
- BOOL; returns true if succesful or false if not. Currently not functional.

**setItemContent( _int_ updateHandle, _string_ contentFolder )**
- Sets the folder that will be stored as the content for an item.
- BOOL; returns true if succesful or false if not.

**setItemPreview( _int_ updateHandle, _string_ previewFile )**
- Sets the primary preview image for the item.
- BOOL; returns true if succesful or false if not.

**submitItemUpdate( _int_ updateHandle, _string_ changeNote )**
- Uploads the changes made to an item to the Steam Workshop; to be called after setting your changes.
- VOID; triggers **_workshop_item_updated** callback.

**getSubscribedItems()**
- Gets a list of all of the items the current user is subscribed to for the current game.
- ARRAY; returns a list of item ID's.

**getItemInstallInfo( _int_ fileID )**
- Gets info about currently installed content on the disc for workshop items that have k_EItemStateInstalled set.
- DICTIONARY; contains size, folder, folder size, and timestamp. Doest not currently work.

**getItemDOwnloadInfo( _int_ fileID)**
- Get info about a pending download of a workshop item that has k_EItemStateNeedsUpdate set.
- DICTIONARY; contains bytes downloaded and bytes total.