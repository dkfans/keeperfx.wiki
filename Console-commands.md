## Introduction

Pressing  the Enter key (Return) on the keyboard opens the chat console in KeeperFX. In multiplayer it can be used to chat, but it also accepts commands.

When you're entering a command, precede it with an exclamation point. So, type ```!quit``` to exit the game.

## Commands

| *command* | *parameters* | *function* |
|:------- |:---------------- |:---------------- |
| comp.checks | PLAYER# | Activates a menu where you can enable/disable active checks for the mentioned player. | 
| comp.events | PLAYER# | Activates a menu where you can trigger events for the mentioned player. | 
| comp.kill | PLAYER# | Destroy the Dungeon Hearth for the mentioned player. | 
| comp.me | # | Configures the computer player for the player to the number used as the parameter. | 
| comp.procs | PLAYER# | Activates a menu where you can enable/disable active processes for the mentioned player. | 
| compuchat | scarce/frequent/none | Set compuchat to scarce/frequent/off |
| create.creature | [creature] [level] [amount]* [owner]*| Spawns a creature. |
| create.gold | [amount] | Spawns gold. |
| create.object | [name] | Spawns an object with the specified name from objects.cfg. |
| create.thing | [class#] [model#] | Takes 2 numbers to spawn whatever. |
| game.load | [saveslot][#] | Loads a save slot, starting at 0. Second number to 1 loads it paused. |
| game.save | [saveslot] | Saves the game, use '0' as a save slot to get first save. More save slots available. |
| give.door | # | Gives you one door to place, type number #. So 1 is WOOD, from trapdoor.cfg |
| give.trap | # | Gives you one trap to place, type number #. So 1 is BOULDER, from trapdoor.cfg |
| magic.instance | [creature] [slot] [instance] | Gives a creature a spell in a specific slot. Or some other slot. |
| map.pool | [creature][#] | Sets how many creatures of that model name are in the pool |
| place.slab | [name] | Spawns a slab with the name from terrain.cfg |
| quit || Exit the game |
| room.available | [roomname] | Makes the room available to build. Accepts 'All' to make all rooms available. |
| reveal || Displays the map |
| stats || Shows playtime and FPS |
| turn || Shows current game turn |
| ver || Shows game version number |

Commands still to document:
https://github.com/dkfans/keeperfx/pull/1040
https://github.com/dkfans/keeperfx/pull/937

