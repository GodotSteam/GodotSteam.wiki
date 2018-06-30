Here is a list of all the functions available in the GodotSteam Server module. Many will reference appID or steamID. AppID always references to a game, applications, or DLC's ID number in Steam. The steamID, however, can reference a user, lobby session, server, or such.

***

### Basics

**serverInit( _int_ ip, _int_ steamPort, _int_ gamePort, _int_ queryPort, _int_ serverMode, _string_ versionString )**
- Initialize the server to Steam.

**serverReleaseCurrentThreadMemory()**
- Frees all API-related memory associated with the calling thread. This memory is released automatically by RunCallbacks so single-threaded servers do not need to call this.

**serverShutdown()**
- Shut down the server connection to Steam.

### Server

**initGameServer( _int_ ip, _int_ steamPort, _int_ gamePort, _int_ queryPort, _int_ serverMode, _string_ versionString )**
- This is called by SteamGameServer_Init and will usually not need to be called directly.

**setProduct( _string_ product )**
- Game product identifier; currently used by the master server for version checking purposes.

**setGameDescription( _string_ description )**
- Description of the game; required field and is displayed in the Steam server browser.

**setModDir( _string_ modDir )**
- If your game is a mod, pass the string that identifies it. Default is empty meaning the app is the original game.

**setDedicatedServer( _bool_ dedicated )**
- Is this a dedicated server? Default is false.

**logOn( _string_ token )**
- Being process to login to a persistent game server account. You need to register for callbacks to determine the result of this operation.

**logOnAnonymous()**
- Login to a generic, anonymous account.

**logOff()**
- Begin process of logging game server out of Steam.

**loggedOn()**
- Status functions.

**secure()**
- Check if game server is secured.

**getSteamID()**
- Get the game server's Steam ID.

**wasRestartRequested()**
- Returns true if the master server has requested a restart. Only returns true once per request.

**setMaxPlayerCount( _int_ max )**
- Max player count that will be reported to server browser and client queries.

**setBotPlayerCount( _int_ bots )**
- Number of bots. Default is zero.

**setServerName( _string_ name )**
- Set the naem of the server as it will appear in the server browser.

**setMapName( _string_ map )**
- Set name of map to report in server browser.

**setPasswordProtected( _bool_ protected )**
- Let people know if your server requires a password.

**setSpectatorPort( _int_ port )**
- Spectator server. Default is zero, meaning it is now used.

**setSpectatorServerName( _string_ name )**
- Name of spectator server. Only used if spectator port is non-zero.

**clearAllKeyValues()**
- Call this to clear the whole list of key/values that are sent in rule queries.

**setKeyValue( _string_ key, _string_ value )**
- Call this to add/update a key/value pair.

**setGameTags( _string_ tags )**
- Set a string defining game tags for this server; optional. Allows users to filter in matchmaking/server browser.

**setGameData( _string_ data )**
- Set a string defining game data for this server; optional. Allows users to filter in matchmaking/server browser.

**setRegion( _string_ region )**
- Region identifier; optional. Default is empty meaning 'world'.

**sendUserConnectAndAuthenticate( _int_ ipClient, _void_ authBlob, _int_ authBlobSize, _int_ steamID )**
- Handles receiving a new connection from a Steam user.  This call will ask the Steam servers to validate the users identity, app ownership, and VAC status.  If the Steam servers are off-line, then it will validate the cached ticket itself which will validate app ownership and identity.  The AuthBlob here should be acquired on the game client using SteamUser()->InitiateGameConnection() and must then be sent up to the game server for authentication.

**createUnauthenticatedUserConnection()**
- Creates a fake user (ie, a bot) which will be listed as playing on the server, but skips validation.

**sendUserDisconnect( _int_ steamID )**
- Should be called whenever a user leaves server; lets Steam internally track which users are currently on which servers.

**updateUserData( _int_ steamID, _string_ name, _int_ score )**
- Update the data to be displayed in the server browser; for regular users you must call this after you recieve a GSUserValidationSuccess callback.

**getAuthSessionTicket( _void_ ticket, _int_ maxTicket, _int_ pcbTicket )**
- Retrieve ticket to be sent to the entity who wishes to authenticate you (using BeginAuthSession API).

**beginAuthSession( _ _void__ authTicket, _int_ cbAuthTicket, _int_ steamID )**
- Begin an authenticated session.

**endAuthSession( _int_ steamID )**
- Stop tracking started by beginAuthSession; called when no longer playing game with this entity;

**cancelAuthTicket( _int_ authTicket )**
- Cancel auth ticket from getAuthSessionTicket; called when no longer playing game with the entity you gave the ticket to.

**userHasLicenceForApp( _int_ steamID, _int_ appID )**
- After receiving a user's authentication data, and passing it to sendUserConnectAndAuthenticate, use to determine if user owns DLC

**requestUserGroupStatus( _int_ steamID, _int_ groupID )**
- Ask if user is in specified group; results returned by GSUserGroupStatus_t.

**handleIncomingPacket( _void_ data, _int_ cbData, _int_ ip, _int_ port )**
- These are used when you've elected to multiplex the game server's UDP socket rather than having the master server updater use its own sockets.

**getNextOutgoingPacket( _void_ out, _int_ maxOut, _int_ address, _int_ port )**
- AFTER calling HandleIncomingPacket for any packets that came in that frame, call this. This gets a packet that the master server updater needs to send out on UDP.

**enableHeartbeats( _bool_ active )**
- Call this as often as you like to tell the master server updater whether or not you want it to be active (default: off).

**setHeartbeatInterval( _int_ interval )**
- You usually don't need to modify this. Pass -1 to use the default value for iHeartbeatInterval. Some mods change this.

**forceHeartbeat()**
- Force a heartbeat to Steam at next opportunity.

**associateWithClan( _int_ clanID )**
- Associate this game server with this clan for the purposes of computing player compatibility.

**computeNewPlayerCompatibility( _int_ steamID )**
- Ask if any of the current players dont want to play with this new player - or vice versa.