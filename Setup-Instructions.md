# IMPORTANT: OLD SETUP INSTRUCTIONS! NOT VALID ANYMORE!

## Setup plugin
1. Download the source from Github and compile it into a jar file.
2. Move the jar file into the plugin folder of your server.
3. Start your server and the plugin will be activated.
4. Go on with the setup game instructions.

***

## Setup game (single server)
1. Import your map with Multiverse-Core. **IMPORTANT:** Every arena needs to be on a seperate world.
2. Start with the `/vh addgame` command to create a new game.
3. Add two teams to your game with the `/vh addteam` command.
4. Next, you have to set the spawn locations for the teams. This is done by standing on the specific location and executing the `/vh addteamspawn` command. The number of team spawns also specifies the maximum amount of players per team.
5. Set the villager spawner location by standing at the center of your arena and executing `/vh setspawner`.
6. Now you have to set a goal for each team. This is the most difficult part of the setup.
Keep in mind that the goal for the team is the goal the team has to shoot and **NOT** the goal the team keeps.
So the goal of a team is usually on the opposite side of the spawns.
For each goal you have to define an area by setting two locations (lower left corner and upper rightcorner) with
C/vh setgoal`
7. Set the 'Waiting Lobby' location by standing at the specified location and executing `/vh setlobby`.
8. Set the playing time (in seconds) of the game with `/vh setplayingtime`.
9. Set the minimum amount of players needed to start the count down of the 'Waiting Lobby' by executing `/vh setminplayers`.
10. Save your setup with `/vh save`.
11. Change the game state from 'Stopped' to 'Waiting' with `/vh start`

***

## Place Join Sign ##
First line: [vh] <br />
Second line: {game} <br/>
! Use  `/vh save` after placing a new join sign !
