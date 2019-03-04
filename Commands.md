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

***

## `/vh addgame <name>`
Creates a new game.
### Arguments
**name** the name of the new game
### Permission
**vh.setup**

***

## `/vh addteam <game> <name> <color>`
Adds a team to an existing game.
### Arguments
**game:** the game to add the team to<br />
**name:** the name of the team to add<br />
**color:** the color of the team (see also: [Team Colors](https://github.com/SimonAtelier/Villager_Hockey/wiki/Team-Colors))<br />
**Example:** `/vh addteam FooArena Yellow YELLOW`
### Permission
**vh.setup**

***

## `/vh addteamspawn <game> <team>`
Adds a team spawn to an existing team.
### Arguments
**game:** the game that already contains the team<br />
**team:** the name of the team to add the spawn to<br />
### Permission
**vh.setup**

***

## `/vh join <game>`
Join an existing game.
### Arguments
**game:** the name of the game to join
### Permission
**vh.base**

***

## `/vh kick <player> <reason>`
Kicks a specified player out of the game.
### Arguments
**player:** the name of the player to kick<br />
**reason:** the reason displayed to the player
### Permission
**vh.admin**

***

## `/vh leave`
With this command a player can leave the game.
### Arguments
**No arguments.**
### Permission
**NONE**

***

## `/vh list`
List all games.
### Arguments
**No arguments.**
### Permission
**vh.setup**

***

## `/vh save <game>`
Saves a game.
### Arguments
**game:** the name of the game to save
### Permission
**vh.setup**

***

## `/vh setgoal <game> <team> <loc>`
Sets the goal of a team.
### Arguments
**game:** the game containing the team<br />
**team:** the team to set the goal for<br />
**loc:** the location id (loc1 or loc2)<br />
**Example:** `/vh setgoal FooArena Yellow loc1`
### Permission
**vh.setup**

***

## `/vh setlobby <game>`
Sets the 'Waiting Lobby' of a game.
### Arguments
**game:** the name of the game to set the lobby for
### Permission
**vh.setup**

***

## `/vh setminplayers <game> <minplayers>`
Sets the minimum players needed to start the lobby count down of a specified game.
### Arguments
**game:** the specified game<br />
**minplayers:** the minimum amount of players needed to start
### Permission
**vh.setup**

***

## `/vh setplayingtime <game> <playingtime>`
Sets the playing time (in seconds) of a specified game.
### Arguments
**game:** the specified game<br />
**playingtime:** the playing time in seconds
### Permission
**vh.setup**

***

## `/vh setspawner <game>`
Sets the villager spawn location for a specified game.
### Arguments
**game:** the specified game<br />
### Permission
**vh.setup**

***

## `/vh help`
Displays the Help.
### Arguments
**No arguments.**
### Permission
**vh.base**

***

## `/vh start <game>`
Sets the state of the game to waiting.
### Arguments
**game:** the name of the game to start
### Permission
**vh.setup**

***

## `/vh stop <game>`
Stops a specified game.
### Arguments
**game:** the name of the game to stop
### Permission
**vh.setup**

***

## `/vh stats`
Shows the game statistics of a player.
### Arguments
**No arguments.**
### Permission
**vh.base**
