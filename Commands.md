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

***

## /vh addgame {name}
Creates a new game.
### Arguments
**name:** the name of the new game to add

***

## /vh addteam {game} {name} {color}
Adds a team to an existing game.
### Arguments
**game:** the game to add the team to<br />
**name:** the name of the team to add<br />
**color:** the color of the team (see also: [Team Colors](https://github.com/SimonAtelier/Villager_Hockey/wiki/Team-Colors))<br />
**Example:** `/vh addteam FooArena Yellow YELLOW`

***

## /vh addteamspawn {game} {team}
Adds a team spawn to an existing team.
### Arguments
**game:** the game that already contains the team<br />
**team:** the name of the team to add (used for game messages)<br />

***

## /vh join {game}
Join an existing game.
### Arguments
**game** the name of the game to join

***

## /vh kick {player} {reason}
Kicks a specified player out of the game.
### Arguments
**player:** the name of the player to kick<br />
**reason:** the reason displayed to the player

***

## /vh leave
With this command a player can leave the game. 
### Arguments
**No arguments.**

***

## /vh list
List all games.
### Arguments
**No arguments.**

***

## /vh save {game}
Saves a game.
### Arguments
**game:** the nam of the game to save 

***

## /vh setgoal {game} {team} {loc}
Sets the goal of a team.
### Arguments
**game:**<br />
**team:**<br />
**loc:**

***

## /vh setlobby {game}
Sets the 'Waiting Lobby' of a game.
### Arguments
**game:** the name of the game to set the lobby for

***

## /vh setminplayers {game} {minplayers}
Sets the minimum players needed to start the lobby count down.
### Arguments
**game:**<br />
**minplayers:**

***

## /vh setplayingtime {game} {playingtime}
Sets the playing time (in seconds) of a game.
### Arguments
**game:**<br />
**playingtime**

***

## /vh setspawner {game}
Sets the villager spawn location.
### Arguments
**game:**<br / >

***

## /vh help
Displays the Help.
### Arguments
**No arguments.**
***

## /vh start {game}
Sets the state of the game to waiting.
### Arguments
**game:** the name of the game to start