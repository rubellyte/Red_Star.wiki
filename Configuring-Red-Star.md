There are several options in the Red Star configuration file you can change to suit your needs.
Many of these things need to be changed before the bot will function correctly.
Below are the options and their descriptions.
### Base options:
- `client_id`: This is your bot's client ID, as shown on the Discord applications page.
- `token`: This is your bot's token, as shown on the Discord applications page. Keep it secret!
- `bot_maintainers`: This is a list of integer user IDs. Any user on this list gains access to the high-level bot management commands (configuration editing, plugin (de)activation, etc). Be careful!
- `plugin_path`: This is where Red Star will load plugin files from.
- `disabled_plugins`: This is a list of plugins not to load. `deactivate plugin true` modifies this list.
- `shelve_path`: This is where Red Star will save persistent plugin storage. Should **not** have an extension; the file is saved differently by platform.
- `shelve_save_interval`: How often Red Star will save persistent plugin storage in seconds.
### Announcer:
Per-server options:
- `greeting_enabled`: This controls whether or not the bot will display `greeting_message` when first loaded.
- `greeting_message`: If enabled, the message the bot will display in the `general` channel when first loaded.
- `new_member_greeting_enabled`: This controls whether or not the bot will display a greeting message to new members.
- `new_member_greeting_message`: If enabled, this message is displayed to new members in the `welcome` channel.
### Anti-Spam:
- `poll_every`: The interval the bot checks for cooldown expiry and removed members.
Per-server options:
- `message_count`: The number of messages which will trigger an infraction if sent within `timeout`.
- `timeout`: The time in seconds within which `message_count` messages must be sent to count as spam.
- `spam_reaction`: If set, the bot will warn spamming users at first threshold by adding a reaction to their messages.
- `spam_delete`: If set, the bot will start deleting spam messages on second threshold.
- `spam_role`: If set to a role ID, the bot will add the role to spamming users on third threshold. Used for temp-muting.
- `spam_role_timeout`: The time after which the `spam_role` will be removed.
- `spam_ban`: If set, the bot will ban users who hit the fourth threshold.
- `thresholds`: The additive thresholds at which `react`, `delete`, `mute`, and `ban` are reached. Ex: If this is set to [1, 1, 2, 2], the bot will start reacting at 1 infraction, deleting at 2, muting at 4, and banning at 6.
- `infraction_timeout`: The time in seconds at which infractions will expire.
### Command Dispatcher
Per-server options:
- `command_prefix`: The prefix the bot will use to look for commands.
- `use_command_channel`: If enabled, the bot will only allow most commands to be used in the channel with type `commands`.
### Custom Commands
- `cc_file`: The file path from which Custom Commands will be loaded.
Per-server options:
- `cc_prefix`: The prefix the bot will use to look for Custom Commands.
### Logger
Per-server options:
- `log_types`: The types of events the bot will log. Valid types: `"message_delete", "message_edit", "member_join", "member_remove"`
### MotD
- `motd_file`: The file path from which MotD will load its messages.
### Music Player
- `download_songs`: If this is set, the bot will download songs to a cache for improved performance.
- `download_songs_timeout`: If `download_songs` is set, the amount of time a cached file can go unplayed before it is deleted.
- `twitch_stream`: If this is set, Twitch streams can be played.
- `ytdl_options`: A dictionary of settings for `youtube-dl`. It is recommended that these be left at default.
Per-server options:
- `allow_pause`: If this is set, the `pausesong` and `resumesong` commands will be enabled.
- `allow_playlists`: If this is set, playlists are allowed.
- `default_volume`: The default volume for music.
- `force_music_channel`: If this is set, the bot will only join the `voice_music` channel.
- `idle_time`: The time that the channel can be empty before the bot auto-disconnects.
- `idle_terminate`: The time that the bot can idle before it clears the queue.
- `max_queue_length`: The maximum number of items in the queue at once.
- `max_video_length`: The maximum length of a video in seconds.
- `no_permission_lines`: A list of lines the bot can use when a user doesn't have permission to do something.
### Miscellaneous Information
- Channel IDs can be obtained by enabling Developer Mode in Discord (Settings > Appearance), right-clicking the channel you want the ID of, and clicking "Copy ID."