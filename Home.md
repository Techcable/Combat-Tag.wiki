Combat Tag
===========
The essential PvP plugin that prevents hit-n-quit players. No longer will the fun of killing other players be ruined!

Combat tag is a plugin that can prevent your players from pvp logging, period. 
Reason why we developed this: 
When your players are in the heat of battle, sometimes someone gets cold feet, and logs out while in combat!
This means that the player can no longer be harmed, because they are offline.
This can be EXTREMELY irritating to other players, because the person they were attacking, is now safe and keeps all of their items.

##Features
- Tracks players in combat
- Custom tag time
- Supports disabling in specified worlds
- Supports disabling commands while in combat
- Use /ct or /combattag to keep track of how long until combat is over
- Spawns an npc or kills the player if they log out in combat


##How it works:
Combat tag makes it impossible to pvp log!
When a player is struck by another player, combat tag logs it in its log.
If one of the players logs off within 10 seconds (time can be changed) of being struck, combat tag comes to play.
Combat tag makes it so that if the player logs off within the ten second field, he spawns an NPC with the same inventory/health as him.
The player that was attacking then can attack the NPC, and the same is done to the logged off player.
If the player kills the NPC, the player that logged off in combat is also killed, and drops everything in their inventory.
If the player causes damage to the NPC, the player that is logged off also takes the damage (including armor).

**Videos**
- [English](http://www.youtube.com/watch?v=g4G5MZmHA9A)
- [Español](http://www.youtube.com/watch?v=EXLi4vgJ-uc)

##Commands
All "ct" can be replaced with "combattag"

- **/ct** -- Check your remaining tag time
- **/ct reload** -- Reload Combat Tag's configuration file
- **/ct wipe** -- Wipes all npcs on the map
- **/ct command add /<command>** -- Adds command to blocked commands list
- **/ct command remove /<command>** -- Removes command from blocked commands list

##Permissions
**Note: Ops automatically get permissions**

- **combattag.ignore** -- Player does not get tagged and doesn't spawn npcs
- **combattag.ignore.pvplog** -- Player does get tagged, but doesn't spawn npcs 
- **combattag.reload** -- Allow player to reload the Combat Tag configuration file
- **combattag.wipe** -- Allow player to wipe all npcs on the map
- **combattag.command** -- Allow player to modify disabled commands from in game
- **combattag.alert** -- Alert people with this permission of a person logging out while in pvp

##Issues
**ALL ISSUES AND FEATURE REQUESTS MUST GO [HERE](http://dev.bukkit.org/bukkit-plugins/combat-tag/tickets/)**

##Configuration
An Explanation of the config file options is avaliable [here](http://dev.bukkit.org/server-mods/combat-tag/pages/config-file/)

###Jenkins
Development builds of this project can be acquired at the provided continuous integration server. 
These builds have not been approved by the BukkitDev staff. Use them at your own risk.

[![Jenkins](http://ftp-chi.osuosl.org/pub/jenkins/art/jenkins-logo/96x96/logo.png)](http://ci.techcable.net/view/Forks/job/Combat%20Tag)

###Source Code
https://github.com/cheddar262/Combat-Tag

###API
- [Javadocs](http://ci.techcable.net/view/Forks/job/Combat%20Tag/javadoc/index.html?com/trc202/CombatTagApi/CombatTagApi.html)
- [Usage](http://dev.bukkit.org/server-mods/combat-tag/pages/using-the-api/)