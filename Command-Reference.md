This page lists all commands and their arguments.
An argument in `(parentheses)` is required, while an argument in `[brackets]` is optional.
### Admin Commands
- Purge: 
  - Syntax: `purge (count) [matchstring]`
  - Permissions: `MANAGE_MESSAGES`
  - Description: Purges `count` messages from the channel it's used in. Optionally search the messages for `matchstring` and only delete messages that match. `matchstring` can be a phrase, or a regular expression (prefix with `re:`).
### Bot Management Commands
- Update_Avatar:
  - Syntax: `update_avatar (URL)`
  - Permissions: `MANAGE_SERVER`
  - Description: Changes the avatar of the bot to the image at `URL`.
- Shutdown:
  - Syntax: `shutdown`
  - Permissions: `MANAGE_SERVER`
  - Description: Shuts down the bot.
### Info Commands
- Help:
  - Syntax: `help [command/category]`
  - Description: Lists information about a command, commands in a category, or lists categories.
### Roles Commands
- CreateRole:
  - Syntax: `createrole (name) (base) [name=string] [colour=FFFFFF] [hoist=bool] [mentionable=bool]`
  - Permissions: `MANAGE_ROLES`
  - Description: Creates a new role named `name` based on `base` with the given parameters.
- EditRole:
  - Syntax: `editrole (name) [name=string] [colour=FFFFFF] [hoist=bool] [mentionable=bool]`
  - Permissions: `MANAGE_ROLES`
  - Description: Edits role `name` with the given parameters.
- DeleteRole:
  - Syntax: `deleterole (name) [position]`
  - Permissions: `MANAGE_ROLES`
  - Description: Deletes role `name`, in the specified position if there's more than one with the same name.
- MoveRole:
  - Syntax: `moverole (name) (position)`
  - Permissions: `MANAGE_ROLES`
  - Description: Moves role `name` to `position` in the list.
- RoleInfo:
  - Syntax: `roleinfo (name)`
  - Description: Returns information about a role.
- ListRoles:
  - Syntax: `listroles`
  - Permissions: `MANAGE_ROLES`
  - Description: Lists every role on the server. Potentially *very* long, so limited access.
### Custom Commands Commands
- CreateCC:
  - Syntax: `createcc (name) (contents)`
  - Description: Creates a Custom Command with name `name` and output `contents`. See the [[Custom Commands|Custom-Commands]] page for more information.
- EditCC:
  - Syntax: `editcc (name) (contents)`
  - Permissions: `MANAGE_MESSAGES` (for editing others' CCs)
  - Description: Changes the output of Custom Command `name` to `contents`.
- DelCC:
  - Syntax: `delcc (name)`
  - Permissions: `MANAGE_MESSAGES` (for deleting others' CCs)
  - Description: Deletes the Custom Command `name`
- CCInfo:
  - Syntax: `ccinfo (name)`
  - Description: Displays information about Custom Command `name`.
- SearchCCs:
  - Syntax: `searchccs (search)`
  - Description: Returns a list of Custom Commands with names matching `search`.
- LockCC:
  - Syntax: `lockcc (name)`
  - Permissions: `MANAGE_MESSAGES`
  - Description: Toggles the lock on Custom Command `name`, preventing it from being used.
### Music Commands
- JoinVoice:
  - Description: Causes the bot to join the voice channel you're in.
- Play:
  - Syntax: `play (URL or search string)`
  - Description: Plays the song specified in the voice channel.
- SkipSong:
  - Permissions: `MUTE_MEMBERS` (for instant skipping)
  - Description: Votes to skip the currently playing song.
- Volume:
  - Syntax: `volume [0-200]`
  - Description: Sets the volume to the given number, or prints the current volume.
- StopSong:
  - Permissions: `MUTE_MEMBERS`
  - Description: Stops the current song and empties the queue.
- Queue:
  - Description: Prints out the song queue.
- NowPlaying:
  - Description: Prints information about the currently playing song.
### Debug Commands
- TestMotDs:
  - Syntax: `testmotds (month) (day) (weekday)`
  - Permissions: `MANAGE_SERVER`
  - Description: Outputs all valid MotDs for the given date.
### Other Commands
- AddMotD:
  - Syntax: `addmotd (month) (day) (line)`
  - Permissions: `MANAGE_SERVER`
  - Description: Adds an MotD for the specified date.
