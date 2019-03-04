# Commands

* [/vh addgame](#vh-addgame-name)
* [/vh addteam](#vh-addteam-game-name-color)
* [/vh addteamspawn](#vh-addteamspawn-game-team)
* [/vh join](#vh-join-game)
* [/vh kick](#vh-kick-player-reason)
* [/vh leave](#vh-leave)
* [/vh list](#vh-list)
* [/vh save](#vh-save-game)
* [/vh setgoal](#vh-setgoal-game-team-loc)
* [/vh setlobby](#vh-setlobby-game)
* [/vh setminplayers](#vh-setminplayers-game-minplayers)
* [/vh setplayingtime](#vh-setplayingtime-game-playingtime)
* [/vh setspawner](#vh-setspawner-game)
* [/vh help](#vh-help)
* [/vh start](#vh-start-game)
* [/vh stop](#vh-stop-game)

### `/vh addgame <name>`
 **Permission:** `vh.setup`\
 **Description:**  Creates a new game.\
 **Arguments:**
 * **name** the name of the new game

***

### `/vh addteam <game> <name> <color>`
**Permission:** `vh.setup`\
**Description:** Adds a team to an existing game.\
**Arguments:**
* **game:** the game to add the team to
* **name:** the name of the team to add
* **color:** the color of the team (see also: [Team Colors](https://github.com/SimonAtelier/Villager_Hockey/wiki/Team-Colors))

**Example:** `/vh addteam FooArena Yellow YELLOW`

***

### `/vh addteamspawn <game> <team>`
**Permission:** `vh.setup`\
**Description:** Adds a team spawn to an existing team.\
**Arguments:**
* **game:** the game that already contains the team
* **team:** the name of the team to add the spawn to

***

### `/vh join <game>`
**Permission:** `vh.base`\
**Description:** Join an existing game.\
**Arguments:**
* **game:** the name of the game to join

***

### `/vh kick <player> <reason>`
**Permission:** `vh.admin`\
**Description:** Kicks a specified player out of the game.\
**Arguments:**
* **player:** the name of the player to kick
* **reason:** the reason displayed to the player

***

### `/vh leave`
**Permission:** -none-\
**Description** Allows the players to leave the game via command.\
**Arguments:** -none-

***

### `/vh list`
**Permission:** `vh.setup`\
**Description:** Lists all existing games.\
**Arguments:** -none-

***

### `/vh save <game>`
**Permission:** `vh.setup`\
**Description:** Saves a game.\
**Arguments:**
* **game:** the name of the game to save

***

### `/vh setgoal <game> <team> <loc>`
**Permission:** `vh.setup`\
**Description:** Sets the goal of a team.\
**Arguments:**
* **game:** the game containing the team<br />
* **team:** the team to set the goal for<br />
* **loc:** the location id (loc1 or loc2)<br />
* **Example:** `/vh setgoal FooArena Yellow loc1`

***

### `/vh setlobby <game>`
**Permission:** `vh.setup`\
**Description:** Sets the 'Waiting Lobby' of a game.\
**Arguments:**
* **game:** the name of the game to set the lobby for

***

### `/vh setminplayers <game> <minplayers>`
**Permission:** `vh.setup`\
**Description:** Sets the minimum players needed to start the lobby count down of a specified game.\
**Arguments:**
* **game:** the specified game<br />
* **minplayers:** the minimum amount of players needed to start

***

### `/vh setplayingtime <game> <playingtime>`
**Permission:** `vh.setup`\
**Description:** Sets the playing time (in seconds) of a specified game.\
**Arguments:**
* **game:** the specified game<br />
* **playingtime:** the playing time in seconds

***

### `/vh setspawner <game>`
**Permission:** `vh.setup`\
**Description:** Sets the villager spawn location for a specified game.\
**Arguments:**
* **game:** the specified game<br />

***

### `/vh help`
**Permission:** `vh.base`\
**Description:** Displays the Help.\
**Arguments:** -none-

***

### `/vh start <game>`
**Permission:** `vh.setup`\
**Description:** Sets the state of the game to waiting.\
**Arguments:**
* **game:** the name of the game to start

***

### `/vh stop <game>`
**Permission:** `vh.setup`\
**Description:** Stops a specified game.\
**Arguments:**
* **game:** the name of the game to stop

***

### `/vh stats`
**Permission:** `vh.base`\
**Description:** Shows the game statistics of a player.\
**Arguments:** -none-
