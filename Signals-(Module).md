Here is a list of all the signals available in the GodotSteam module.  These are primarily Steam callbacks and require you to run Steam.run_callbacks() in your process() function.

***

### App Signals

**_dlc_installed**
- Triggered after the current user gains ownership of DLC and that DLC is installed.
- Emits signal **dlc_installed** in response to function **installDLC**.
- Sends along the app ID.

**_file_details_result**
- Called after requesting the details of a specific file.
- Emits signal **file_details_result** in response to function **getFileDetails**.
- Sends along the result as an INT, the file size, the file hash, and related flags.

**_new_launch_url_parameters**
- Triggered after the user executes a steam url with command line or query parameters such as steam://run/<appid>//?param1=value1;param2=value2;param3=value3; while the game is already running. The new params can be queried with getLaunchCommandLine and getLaunchQueryParam.</appid>
- Emits signal **new_launch_url_parameters**.
- Does not send any data.

### Friends Signals

**_avatar_loaded**
- Called when a large avatar is loaded if you have tried requesting it when it was unavailable.
- Emits signal **avatar_loaded** in response to function **getFriendAvatar**.
- Sends along the Steam ID associated with the avatar, the avatar size, and data buffer ot be turned into an image.

**_request_clan_officer_list**
- Marks the return of a request officer list call.
- Emits signal **request_clan_officer_list** in response to function **requestClanOfficerList**.
- Sends along the message and list as an ARRAY.

**_clan_activity_downloaded**
- Called when a Steam group activity has received.
- Emits signal **clan_activity_downloaded** in response to function **downloadClanActivityCounts**.
- Sends along the activity as a DICTIONARY.

**_friend_rich_presence_update**
- Called when rich presence data has been updated for a user, this can happen automatically when friends in the same game update their rich presence, or after a call to **requestFriendRichPresence**.
- Emits signal **friend_rich_presence_update**.
- Sends along their Steam ID and the app's ID.

**_enumerate_following_list**
- Returns the result of **enumerateFollowingList**.
- Emits signal **enumerate_following_list** in response to function ****.
- Sends along the message and list as an ARRAY.

**_get_follower_count**
- Returns the result of **getFollowerCount**.
- Emits signal **get_follower_count**.
- Sends along the result as an INT, the user's Steam ID, and the count.

**_is_following**
- Returns the result of **isFollowing**.
- Emits signal **is_following**.
- Sends along the result as an INT, the user's Steam ID, and if they are following.

**_connected_chat_join**
- Called when a user has joined a Steam group chat that the we are in.
- Emits signal **connected_chat_join**.
- Sends along the chat ID and the user's Steam ID.

**_connected_chat_leave**
- Called when a user has left a Steam group chat that the we are in.
- Emits signal **connected_chat_leave**.
- Sends along the chat ID, the user's Steam ID, if they were kicked, and if they were dropped.

**_connected_clan_chat_message**
- Called when a chat message has been received in a Steam group chat that we are in.
- Emits signal **connected_clan_chat_message**.
- Sends along the chat message.

**_connected_friend_chat_message**
- Called when chat message has been received from a friend.
- Emits signal **connected_friend_chat_message**.
- Sends along the chat message.

**_join_requested**
- Called when the user tries to join a lobby from their friends list or after a user accepts an invite by a friend with **inviteUserToGame**.
- Emits signal **join_requested** in response to receiving a Steam invite.
- Sends along requesting user's Steam ID and the lobby ID.

**_overlay_toggled**
- Posted when the Steam Overlay activates or deactivates. The game can use this to be pause or resume single player games.
- Emits signal **overlay_toggled**.
- Sends along true/false.

**_join_game_requested**
- Called when the user tries to join a game from their friends list or after a user accepts an invite by a friend with **inviteUserToGame**.
- Emits signal **join_game_requested** in response to receiving a Steam invite.
- Send along the requesting user's Steam ID and a connection string from Rich Presense. Generally that is set when the game or lobby is created.

**_change_server_requested**
- This callback is made when joining a game. If the user is attempting to join a lobby, then the callback GameLobbyJoinRequested_t will be made.
- Emits signal **change_server_requested**.
- Sends along the server name and password.

**_join_clan_chat_complete**
- Posted when the user has attempted to join a Steam group chat via **joinClanChatRoom**.
- Emits signal **join_clan_chat_complete**.
- Sends along the chat ID and response as an INT.

**_persona_state_change**
- This is called when a user has some kind of change.
- Emits signal **persona_state_change**.
- Sends along the Steam ID of the user changed and related flags.

**_name_changed**
- Reports the result of an attempt to change the current user's persona name.
- Emits signal **name_changed** in response to function **setPersonaName**.
- Sends along the remote success as a BOOL, local success as a BOOL, and result as an INT.

### Matchmaking Signals

**_favorites_list_accounts_updated**
- Called when an account on your favorites list is updated.
- Emits signal **favorites_list_accounts_updated**.
- Sends along the result.

**_favorites_list_changed**
- A server was added/removed from the favorites list, you should refresh now.
- Emits signal **favorites_list_changed**.
- Sends along a dictionary containing the new IP, new query port, new connection port, app ID, any new flags, add (?), and account ID.

**_lobby_Message**
- A chat (text or binary) message for this lobby has been received.
- Emits signal **lobby_Message** in response to an incoming message.
- Sends along the result, user sending the message, the message itself, and the type.

**_lobby_chat_update**
- A lobby chat room state has changed, this is usually sent when a user has joined or left the lobby.
- Emit signal **lobby_chat_update**.
- Sends along the lobby ID, the Steam ID of the user who changed, the Steam ID of the user who is making the change, and the chat state.

**_lobby_created**
- Result of our request to create a Lobby. At this point, the lobby has been joined and is ready for use.
- Emits signal **lobby_created** in response to function **createLobby**.
- Sends along the connect status as an INT and the lobby ID.

**_lobby_data_update**
- The lobby metadata has changed.
- Emits signals **lobby_data_update**.
- Sends along the success as a BOOL, the lobby ID, the member's Steam ID, and the key.

**_lobby_joined**
- Recieved upon attempting to enter a lobby. Lobby metadata is available to use immediately after receiving this.
- Emits signal **lobby_joined**.
- Sends along lobby ID, permssions, if locked or not, and the response as an INT.

**_lobby_game_created**
- A game server has been set via **setLobbyGameServer** for all of the members of the lobby to join. It's up to the individual clients to take action on this; the typical game behavior is to leave the lobby and connect to the specified game server; but the lobby may stay open throughout the session if desired.
- Emits signal **lobby_game_created**.
- Sends along the lobby ID, the server ID, the server's IP, and the server's port.

**_lobby_invite**
- Someone has invited you to join a Lobby. Normally you don't need to do anything with this, as the Steam UI will also display a 'user has invited you to the lobby, join?' notification and message.
- Emits signal **lobby_invite** in response to sending a Steam invite.
- Sends along inviter's Steam ID, the lobby ID, and the game ID.

**_lobby_match_list**
- Result when requesting the lobby list.
- Emits signal **lobby_match_list** in response to function **requestLobbyList**.
- Sends along an ARRAY of lobbies.

### Networking Signals

**_p2p_session_connect_fail**
- Called when a user sends a packet and it fails.
- Emits signal **p2p_session_connect_fail**.
- Sends along the user's Steam ID and the failure reason.

**_p2p_session_request**
- Called when a user sends a packet.
- Emits signal **p2p_session_request**.
- Sends along the user's Steam ID.

### Screenshot Signals

**_screenshot_ready**
- A screenshot successfully written or otherwise added to the library and can now be tagged.
- Emits signal **screenshot_ready** in response to function **writeScreenshot**, **addScreenshotToLibrary**, or **triggerScreenshot**.
- Sends along the handle and result as an INT.

**_screenshot_requested**
- A screenshot has been requested by the user from the Steam screenshot hotkey. This will only be called if hookScreenshots has been enabled, in which case Steam will not take the screenshot itself.
- Emits signal **screenshot_requested**.
- Does not send any data.

### UGC Signals

**_item_created**
- Called when a new workshop item has been created.
- Emits signal **item_created** in response to function **createItem**.
- Sends along the result as an INT, the file ID, and if the TOS is accepted.

**_item_installed**
- Called when a workshop item has been installed or updated.
- Emits signal **item_installed**.
- Sends along the app ID and file ID.

**_item_updated**
- Called when an item update has completed.
- Emits signal **item_updated** in response to function **submitItemUpdate**.
- Sends along the result as an INT and if the TOS is accepted.

### User Signals

**_client_game_server_deny**
- Sent by the Steam server to the client telling it to disconnect from the specified game server, which it may be in the process of or already connected to. The game client should immediately disconnect upon receiving this message. This can usually occur if the user doesn't have rights to play on the game server.
-  Emits signal **client_game_server_deny**.
- Sends along the app ID, the IP address, the server port, secure (?), and the reason as an INT.

**_encrypted_app_ticket_response**
- Called when an encrypted application ticket has been received.
- Emits signal **encrypted_app_ticket_response**.
- Sends along the result.

**_game_web_callback**
- Sent to your game in response to a steam://gamewebcallback/ command from a user clicking a link in the Steam overlay browser. You can use this to add support for external site signups where you want to pop back into the browser after some web page signup sequence, and optionally get back some detail about that.
- Emits signal **game_web_callback**.
- Sends along the URL.

**_get_auth_session_ticket_response**
- Result when creating an auth session ticket.
- Emits signal **get_auth_session_ticket_response** in response to function **getAuthSessionTicket**.
- Sends along the auth ID and the result as an INT.

**_ipc_failure**
- Called when the callback system for this client is in an error state (and has flushed pending callbacks). When getting this message the client should disconnect from Steam, reset any stored Steam state and reconnect. This usually occurs in the rare event the Steam client has some kind of fatal error.
- Emits signal **ipc_failure**.
- Sends along the type as an INT.

**_licenses_updated**
- Called whenever the users licenses (owned packages) changes.
- Emits signal **licenses_updated**.
- Does not send any data.

**_microtransaction_auth_response**
- Called when a user has responded to a microtransaction authorization request.
- Emits signal **microtransaction_auth_response**.
- Sends along the app ID, the order ID, and if it was authorized.

**_steam_server_connect_failed**
- Called when a connection attempt has failed. This will occur periodically if the Steam client is not connected, and has failed when retrying to establish a connection.
- Emits signal **steam_server_connect_failed**.
- Sends along the result as an INT and if it is retrying as a BOOL.

**_steam_server_connected**
- Called when a connections to the Steam back-end has been established. This means the Steam client now has a working connection to the Steam servers. Usually this will have occurred before the game has launched, and should only be seen if the user has dropped connection due to a networking issue or a Steam server update.
- Emits signal **steam_server_connected**.
- Does not send any data.

**_steam_server_disconnected**
- Called if the client has lost connection to the Steam servers. Real-time services will be disabled until a matching SteamServersConnected_t has been posted.
- Emits signal **steam_server_disconnected**.
- Does not send any data.

**_store_auth_url_response**
- Response when we have recieved the authentication URL after a call to requestStoreAuthURL.
- Emits signal **store_auth_url_response**.
- Sends along the URL.

**_validate_auth_ticket_response**
- Called when an auth ticket has been validated.
- Emits signal **validate_auth_ticket_response** in response to function **beginAuthSession**.
- Sends along the auth ID, the response as an INT, and the owner's Steam ID.

### User Stats Signals

**_global_achievement_percentages_ready**
- Called when the global achievement percentages have been received from the server.
- Emits signal **global_achievement_percentages_ready** in response to function **requestGlobalAchievementPercentages**.
- Sends along the game ID and result as an INT.

**_global_stats_received**
- Called when the global stats have been received from the server.
- Emits signal **global_stats_received**.
- Sends along the game ID and the result.

**_leaderboard_find_result**
- Result when finding a leaderboard.
- Emits signal **leaderboard_find_result** in response to function **findLeaderboard**.
- Sends along the leaderboard handle and if it was found.

**_leaderboard_scores_downloaded**
- Called when scores for a leaderboard have been downloaded and are ready to be retrieved.
- Emits signal **leaderboard_scores_downloaded** in response to function **downloadLeaderboardEntries**.
- Sends along the leaderboards as an ARRAY.

**_leaderboard_score_uploaded**
- Result indicating that a leaderboard score has been uploaded.
- Emits signal **leaderboard_score_uploaded** in response to function **uploadLeaderboardScore**.
- Sends along the success, the score, the scored changed, the new global rank, and the previous global rank.

**_leaderboard_ugc_set**
- Result indicating that user generated content has been attached to one of the current user's leaderboard entries.
- Emits signal **leaderboard_ugc_set**.
- Sends along the leaderboard handle and the result.

**_number_of_current_players**
- Gets the current number of players for the current app ID.
- Emits signal **number_of_current_players** in response to function **getNumberOfCurrentPlayers**.
- Sends along the success and player numbers.

**_user_achievement_icon_fetched**
- Result of an achievement icon that has been fetched.
- Emits signal **user_achievement_icon_fetched** in response to function **getAchievementIcon**.
- Sends along 
emit_signal("user_achievement_icon_fetched", gameID, achievementName, achieved, iconHandle);

**_user_achievement_stored**
- Result of a request to store the achievements on the server, or an "indicate progress" call. If both current progress and max progress are zero, that means the achievement has been fully unlocked.
- Emits signal **user_achievement_stored** in response to function **setAchievement**.
- Sends along the game ID, the achievement group, the name, the current progress and the maximum progress.

**_user_stats_received**
- Called when the latest stats and achievements for a specific user (including the local user) have been received from the server.
- Emits signal **user_stats_received** in response to function **requestCurrentStats** or **requestUserStats**.
- Sends along the game ID, the result as an INT, and the user's Steam ID.

**_user_stats_stored**
- Result of a request to store the user stats.
- Emits signal **user_stats_stored** in response to function **storeStats** or **indicateAchievementProgress**.
- Sends along the game ID and result as an INT.

**_user_stats_unloaded**
- Callback indicating that a user's stats have been unloaded. Call RequestUserStats again before accessing stats for this user.
- Emits signal **user_stats_unloaded**.
- Sends along the user's Steam ID.

### Utility Signals

**_check_file_signature**
- CallResult for checkFileSignature.
- Emits signal **check_file_signature**.
- Sends along the signature result.

**_gamepad_text_input_dismissed**
- Called when the big picture gamepad text input has been closed.
- Emits signal **gamepad_text_input_dismissed**.
- Sends along the text from input and the length.

**_ip_country**
- Called when the country of the user changed. The country should be updated with getIPCountry.
- Emits signal **ip_country**.
- Does not send any data.

**_low_power**
- Called when running on a laptop and less than 10 minutes of battery is left, and then fires then every minute afterwards.
- Emits signal **low_power**.
- Sends along the power as an INT.

**_steam_api_call_completed**
- Called when a SteamAPICall_t has completed (or failed)
- Emits signal **steam_api_call_completed**.
- Sends along the async call, the callback as an INT, and the parametere as an INT.

**_steam_shutdown**
- Called when Steam wants to shutdown.
- Emits signal **steam_shutdown**.
- Does not send any data.