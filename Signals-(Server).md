Here is a list of all the signals available in the GodotSteam Server module.

***

**_server_Connect_Failure**
- Server has failed connecting to the Steam back-end. Provides a result reason and possibly retrying.

**_server_Connected**
- Server has connected to the Steam back-end; serverData has no fields.

**_server_Disconnected**
- Called if the client has lost connection to the Steam servers. Real-time services will be disabled until a matching SteamServersConnected_t has been posted.

**_client_approved**
- Client has been approved to connect to this game server.

**_client_Denied**
- Client has been denied to connection to this game server.

**_client_Kick**
- Request the game server should kick the user.

**_client_Achieve_Status**
- Client achievement info.

**_policy_Response**
- Received when the game server requests to be displayed as secure (VAC protected).  m_bSecure is true if the game server should display itself as secure to users, false otherwise.

**_gameplay_Stats**
- Game server gameplay stats info.

**_client_Group_Status**
- Sent as a reply to RequestUserGroupStatus().

**_reputation**
- Sent as a reply to GetServerReputation().

**_associate_Clan**
- Sent as a reply to AssociateWithClan().

**_player_Compat**
- Sent as a reply to ComputeNewPlayerCompatibility().