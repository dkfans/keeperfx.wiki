## Introduction

Pressing  the Enter key (Return) on the keyboard opens the chat console in KeeperFX. In multiplayer it can be used to chat, but it also accepts commands.

When you're entering a command, precede it with an exclamation point. So, type ```!quit``` to exit the game.

## Commands

| *command* | *parameters* | *function* |
|:------- |:---------------- |:---------------- |
| cls || Clears console messages |
| comp.checks | PLAYER# | Activates a menu where you can enable/disable active checks for the mentioned player | 
| comp.events | PLAYER# | Activates a menu where you can trigger events for the mentioned player | 
| comp.kill | PLAYER# | Destroy the Dungeon Hearth for the mentioned player | 
| comp.me | # | Configures the computer player for the player to the number used as the parameter | 
| comp.procs | PLAYER# | Activates a menu where you can enable/disable active processes for the mentioned player | 
| compuchat | scarce/frequent/none | Set compuchat to scarce/frequent/off. Also 0/1/2 |
| conceal | # | Conceals the map. Optional param to be subtile range from cursor instead |
| create.creature | [creature] [level] [amount]* [owner]*| Spawns a creature |
| create.gold | [amount] | Spawns gold |
| create.object | [name] | Spawns an object with the specified name from objects.cfg |
| create.thing | [class#] [model#] | Takes 2 numbers to spawn whatever |
| cursor.pos || Shows the subtile position of the cursor |
| fps | # | Displays the framerate, or sets it to the specified value |
| frametime || Displays how long the game needs to draw one frame. Can be used to visualize slowdowns |
| frametime.max || Same as frametime, but shows the max value over the past second, to more easily detect temporary slowdowns |
| game.load | [saveslot][#] | Loads a save slot, starting at 0. Second number to 1 loads it paused |
| game.save | [saveslot] | Saves the game, use '0' as a save slot to get first save. More save slots available |
| give.door | # | Gives you one door to place, type number #. So 1 is WOOD, from trapdoor.cfg |
| give.trap | # | Gives you one trap to place, type number #. So 1 is BOULDER, from trapdoor.cfg |
| magic.instance | [creature] [slot] [instance] | Gives a creature a spell in a specific slot. Or some other slot |
| map.pool | [creature][#] | Sets how many creatures of that model name are in the pool |
| mapwho.info | [stl_x][stl_y] | Shows some info about Subtile. Cursor coordinates are used as default |
| place.slab | [name] | Spawns a slab with the name from terrain.cfg |
| player.score | PLAYER# | Displays the score of the mentioned player | 
| player.flag | PLAYER#, [#] | Displays the value of script flag # of the mentioned player | 
| quit || Exit the game |
| room.available | [roomname] | Makes the room available to build. Accepts 'All' to make all rooms available |
| sound.test | # | Play any sound from the game 1 - 1034|
| speech.test | # | Play any speech from the game 1 - 125, Messages can be found <a href="https://github.com/dkfans/keeperfx/blob/master/lang/speech_eng.pot">here</a> |
| reveal | # | Displays the map. Optional param to be subtile range from cursor instead |
| stats || Shows playtime and FPS |
| thing.get | [thing_id] | Select thing # so it could be affected by other commands. Without ID grabs thing at mouse cursor |
| thing.info || Print some info about **selected** thing |
| thing.move | [stl_x][stl_y][stl_z] | Move **selected** thing to position, or when left empty to current location of a cursor |
| time || Shows current playtime  |
| timer.toggle || Sets game turn to be displayed on "bonus timer" - on-screen time field  |
| timer.switch || Switch the on-screen time field to real time/game turn |
| turn || Shows current game turn |
| volume || Displays current volume values |
| volume.sound | # | Set sound volume values |
| volume.music | # | Set music volume values |
| ver || Shows game version number |

Commands still to document:

~~https://github.com/dkfans/keeperfx/pull/1040~~

~~https://github.com/dkfans/keeperfx/pull/937~~

https://github.com/dkfans/keeperfx/pull/942

~~https://github.com/dkfans/keeperfx/pull/1381~~

