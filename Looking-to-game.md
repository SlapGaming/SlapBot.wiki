# Looking-to-game

An over-engineered way to let people now that you're looking to play a certain game...

Users can join and leave groups that are tied to a specific game. You should then be able to simply `@mention` the group when you're looking to play that game.

## Structure
* Groups for games, single Discord Group per game. Needs allow mention permission.
* Group format: `abbreviation | full game name`
* Command structure: `@bot <command>`, configurable prefix.
* Global config file under `yaml/config.yaml`

### Commands: Power users
* `@bot add/remove <abbreviation=6> <name+>` - Adds/Remove a game group. This needs to happen first, cause we need to create the group on discord. e.g.: when supplied with `lol` `League of Legends`, discord group would be 'lol | League of Legends'. Typing `@lol` should still work with autocomplete.

### Commands: Everyone 
* `@bot request <fullname>` - Request a new game be added to the bot. (To prevent users from creating thousands of groups, is this necessary for our small server?)
* `@bot info <identifier>` - rich embed with fullname, total number of players, list of online players
* `@bot subscribe/unsubscribe <identifier>` - Join/leave a game group. alias: `join`/`leave` `sub`/`unsub`

### Usage
Users can invite others by simply `@mentioning` the group... 
Alternatively, a looking-to-play-right-now which creates a rich text embed?