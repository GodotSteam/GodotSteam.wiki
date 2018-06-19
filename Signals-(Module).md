Here is a list of all the signals available in the GodotSteam module.

***

**_lobby_created**
- Signal the lobby has been created.

**_lobby_joined**
- Signal that lobby has been joined.

**_lobby_invite**
- Signal that a lobby invite was sent.

**_join_requested**
- Signal a game/lobby join has been requested.

**_avatar_loaded**
- _Currently not functional in Godot 3 branch_
- Signal that the avatar has been loaded.

**_number_of_current_players**
- Signal number of current players (online + offline).

**_leaderboard_loaded**
- Signal a leaderboard has been loaded or has failed.

**_leaderboard_uploaded**
- Signal a leaderboard entry has been uploaded.

**_leaderboard_entries_loaded**
- Signal leaderboard entries are downloaded.

**_overlay_toggled**
- Signal when overlay is triggered.

**_low_power**
- Signal when battery power is running low, less than 10 minutes left.

**_server_connected**
- When connected to a server.

**_server_disconnected**
- When disconnected from a server.

**_dlc_installed**
- Posted after the user gains ownership of DLC & that DLC is installed.

**_get_auth_session_ticket_response**
- Response from getAuthSessionTicket.

**_validate_auth_ticket_response**
- Called when an authentication ticket has been validated.

**_screenshot_ready**
- A screenshot has been requested by the user.

**_user_stats_received**
- User stats are ready.

**_global_achievement_percentages_ready**
- Global achievements percentages are ready.

**_user_achievement_icon_fetched**
- Result of an achievement icon that has been fetched.