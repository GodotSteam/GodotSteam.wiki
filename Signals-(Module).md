Here is a list of all the signals available in the GodotSteam module.  These are primarily Steam callbacks and require you to run Steam.run_callbacks() in your process() function.

***

**file_details_result**
- Signals when the file details are acquired.
- Returns result (int), file size, file hash, flags (int).

**join_requested**
- Signals that a lobby join has been requested.
- Returns the Steam ID of the user requesting and the lobby ID.

**join_games_requested**
- Signals that a game join has been requested.
- Returns the Steam ID of the user requesting and the connection string used to join the game.

**avatar_loaded**
- _Currently does not work in Godot 3!_
- Signals that the avatar has been loaded.
- Returns the Steam ID associated with the user, the avatar size, and avatar buffer data to be loaded as an image.

**name_changed**
- Signals that the user's persona name was changed successfully.
- Returns Steam success, local success, and result (int).

**clan_activity_downloaded**
- Signals that clan activity has been downloaded and is ready to view.
- Returns a dictionary containing online (int), in-game (int), and chatting (int).

**request_clan_officer_list**
- Signals that a list of clan officers is available to view.
- Returns a message of how many officers there are and a dictionary list of their names and IDs.

**friend_rich_presence_update**
- Signals that a friend's rich presence has been updated.
- Returns their Steam ID and App ID.

**join_clan_chat_complete**
- Signals a clan chat has been joined.
- Returns the chat ID and the response (int).

**connected_clan_chat_message**
- Signals a clan message has been received.
- Returns a dictionary containing the success and, if successful, the message, type (int), and user ID of the chatter.

**connected_chat_join**
- Signals a user has joined a clan chat.
- Returns the chat ID and their Steam ID.

**connected_chat_leave**
- Signals a user has left a clan chat.
- Returns the chat ID, their Steam ID, if they were kicked, and if they were dropped.

**get_follower_count**
- Signals the followers count has been acquired.
- Returns the result (int), the user's Steam ID, and the follower count.

**is_following**
- Signals the response to whether the given users is following.
- Returns the result (int), the user's Steam ID, and if they are following or not.

**enumerate_following_list**
- Signals the following list is ready to view.
- Returns a message of how many followers there are and a dictionary list of the IDs.

**persona_state_change**
- Signals when a user's persona has changed.
- Returns the user's Steam ID and what has changed as a flag (int).

**lobby_match_list**
- Signal for the list of matching lobbies.
- Returns an array of lobby IDs.

**lobby_game_created**
- Signal when a lobby game is created.
- Returns the lobby ID, the server ID (if applicable), the IP, and the port.

**lobby_message_received**
- Signal when a lobby chat message is received.
- Returns the message only.

**number_of_current_players**
- Signals the current number of players.
- Returns if successful or not and the number of players.

**leaderboard_loaded**
- Signal that a leaderboard has been loaded for view.
- Returns the handle and number found.

**leaderboard_uploaded**
- Signals that a leaderboard entry was uploaded.
- Returns success, the score, the score changed, new global rank, and previous global rank.

**leaderboard_entries_loaded**
- Signals that leaderboard entries are loaded.
- Returns no data, just fires.

**overlay_toggled**
- Signals when the overlay is triggered.
- Return true/false.

**low_power**
- Signals when battery power is running low; less than 10 minutes left.
- Returns power (int).

**lobby_created**
- Signal that a lobby has been created.
- Returns the result (int) and lobby ID.

**lobby_joined**
- Signals that a lobby has been joined.
- Returns the lobby ID, permissions (int), if it is locked, and response (int).

**lobby_invite**
- Signals that a lobby invite was sent.
- Returns the inviter's Steam ID, the lobby ID, and the game ID.

**connection_changed**
- Signals a server has a connection change.
- Returns true if connected and false if disconnected.

**dlc_installed**
- Signals aftera  user gains ownership of DLC and that DLC is installed.
- Returns the app ID.

**get_auth_session_ticket_response**
- Signals from getAuthSessionTicket.
- Returns the auth ticket and result (int).

**validate_auth_ticket_response**
- Signal sent when an auth ticket is validated.
- Returns the auth ID, response (int), and owner ID.

**screenshot_ready**
- Signal when a screenshot has been requested.
- Returns the handle and result (int).

**user_stats_received**
- Signals that user statistics are ready.
- Returns the game ID, the result (int), and user's Steam ID.

**user_stats_stored**
- Signals that user statistics have been sent to Steam and stored successfully
- Returns the game ID and the result (int).

**user_achievements_stored**
- Signals that the given user achievement has been sent to Steam and stored successfully. NOTE: it will only fire if the achievement has not been unlocked / achieved prior, with exception of percentage based achievements.
- Returns the game ID, achievement group, achievement name, current progress (int), and maximum progress (int).

**user_achievement_icon_fetched**
- Signals the result of an achievement icon being acquired.
- Returns the game ID, the achievement name, if it was achieved, and the icon handle.

**global_achievement_percentages_ready**
- Signals that the global achievement percentages have been acquired.
- Returns the game ID and result (int).

**workshop_item_created**
- Signals a workshop item has been created.
- Returns the result (int), file ID, and if the TOS has been accepted.

**workshop_item_updated**
- Signals a workshop item has been updated.
- Returns the result (int) and if the TOS has been accepted.

**workshop_item_installed**
- Signals when a workshop item has been installed or updated.
- Returns the app ID and file ID.

**p2p_session_request**
- Signals when a user sends a packet.
- Returns the remote Steam ID.

**p2p_session_connect_fail**
- Signals when a user sends a packet but it fails.
- Returns the remote Steam ID and failure reason.