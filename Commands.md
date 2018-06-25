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

## /vh addgame {name}
Creates a new game.
**permission:** vh.setup
### Arguments
**name:** the name of the new game

***

## /vh addteam {game} {name} {color}
Adds a team to an existing game.
**permission:** vh.setup
### Arguments
**game:** the game to add the team to<br />
**name:** the name of the team to add<br />
**color:** the color of the team (see also: [Team Colors](https://github.com/SimonAtelier/Villager_Hockey/wiki/Team-Colors))<br />
**Example:** `/vh addteam FooArena Yellow YELLOW`

***

## /vh addteamspawn {game} {team}
Adds a team spawn to an existing team.
###Permission### 
**vh.setup**
### Arguments
**game:** the game that already contains the team<br />
**team:** the name of the team to add the spawn to<br />

***

## /vh join {game}
Join an existing game.
**permission:** vh.base
### Arguments
**game:** the name of the game to join

***

## /vh kick {player} {reason}
Kicks a specified player out of the game.
**permission:** vh.setup
### Arguments
**player:** the name of the player to kick<br />
**reason:** the reason displayed to the player

***

## /vh leave
With this command a player can leave the game. 
**permission:** NONE
### Arguments
**No arguments.**

***

## /vh list
List all games.
**permission:** vh.setup
### Arguments
**No arguments.**

***

## /vh save {game}
Saves a game.
**permission:** vh.setup
### Arguments
**game:** the name of the game to save 

***

## /vh setgoal {game} {team} {loc}
Sets the goal of a team.
**permission:** vh.setup
### Arguments
**game:** the game containing the team<br />
**team:** the team to set the goal for<br />
**loc:** the location id (loc1 or loc2)<br />
**Example:** `/vh setgoal FooArena Yellow loc1`

***

## /vh setlobby {game}
Sets the 'Waiting Lobby' of a game.
**permission:** vh.setup
### Arguments
**game:** the name of the game to set the lobby for

***

## /vh setminplayers {game} {minplayers}
Sets the minimum players needed to start the lobby count down of a specified game.
**permission:** vh.setup
### Arguments
**game:** the specified game<br />
**minplayers:** the minimum amount of players needed to start

***

## /vh setplayingtime {game} {playingtime}
Sets the playing time (in seconds) of a specified game.
**permission:** vh.setup
### Arguments
**game:** the specified game<br />
**playingtime:** the playing time in seconds

***

## /vh setspawner {game}
Sets the villager spawn location for a specified game.
**permission:** vh.setup
### Arguments
**game:** the specified game<br />

***

## /vh help
Displays the Help.
**permission:** vh.base
### Arguments
**No arguments.**

***

## /vh start {game}
Sets the state of the game to waiting.
**permission:** vh.setup
### Arguments
**game:** the name of the game to start

***

## /vh stop {game}
Stops a specified game.
**permission:** vh.setup
### Arguments
**game:** the name of the game to stop

***

## /vh stats
Shows the game statistics of a player.
**permission:** vh.base
### Arguments
**No arguments.**
