There are several options in the Red Star configuration file you can change to suit your needs.
Many of these things need to be changed before the bot will function correctly.
Below are the options and their descriptions.
### Base options:
- `client_id`: This is your bot's client ID, as shown on the Discord applications page.
- `token`: This is your bot's token, as shown on the Discord applications page. Keep it secret!
- `plugin_path`: This is where Red Star will load plugin files from.
- `shelve_path`: This is where Red Star will save persistent plugin storage. Should **not** have an extension; the file is saved differently by platform.
- `shelve_save_interval`: How often Red Star will save persistent plugin storage.
### Announcer:
- `greeting_enabled`: This controls whether or not the bot will display `greeting_message` when first loaded.
- `greeting_message`: If enabled, the message the bot will display when first loaded.
- `greeting_channel`: A channel ID string; the channel in which `greeting_message` will display.
- `new_member_greeting_enabled`: This controls whether or not the bot will display a greeting message to new members.
- `new_member_greeting_message`: If enabled, this message is displayed to new members.
- `new_member_greeting_channel`: A channel ID string; the channel in which `new_member_greeting_message` will be sent.
### Command Dispatcher
- `command_prefix`: The prefix the bot will use to look for commands.
- `use_command_channel`: If enabled, the bot will only allow most commands to be used in `command_channel`.
- `command_channel`: The channel in which commands must be used, if `use_command_channel` is enabled.
### Custom Commands
- `cc_file`: The file path from which Custom Commands will be loaded.
- `cc_prefix`: The prefix the bot will use to look for Custom Commands.
### Logger
- `log_channel`: The channel in which log messages will be sent.
- `log_types`: The types of events the bot will log. Valid types: `"message_delete", "message_edit", "member_join", "member_remove"`
### MotD
- `motd_file`: The file path from which MotD will load its messages.
- `motd_channel`: A channel ID string; the channel in which MotD will send its messages.
### Music Player
- `allow_pause`: If this is set, the `pausesong` and `resumesong` commands will be enabled.
- `allow_playlists`: If this is set, playlists are allowed.
- `default_volume`: The default volume for music.
- `download_songs`: If this is set, the bot will download songs to a cache for improved performance.
- `download_songs_timeout`: If `download_songs` is set, the amount of time a cached file can go unplayed before it is deleted.
- `force_music_channel`: If this is set, the bot will only join `music_channel`
- `max_queue_length`: The maximum number of items in the queue at once.
- `max_video_length`: The maximum length of a video in seconds.
- `music_channel`: A channel ID string; the channel which the bot can join if `force_music_channel` is set.
- `no_permission_lines`: A list of lines the bot can use when a user doesn't have permission to do something.
- `twitch_stream`: If this is set, Twitch streams can be played.
- `ytdl_options`: A dictionary of settings for `youtube-dl`. It is recommended that these be left at default.
### Miscellaneous Information
- Channel IDs can be obtained by enabling Developer Mode in Discord (Settings > Appearance), right-clicking the channel you want the ID of, and clicking "Copy ID."