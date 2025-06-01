## Introduction

This page will explain how to add a downloaded creature to your game. Do this if:  
a) You're a mapmaker and want to include a new creature on your map.  
b) You just like a creature and you want to include it in your own game.  

In case of scenario B, please consider downloading a map with this creature already included instead. If you dismiss this option, please read on.

## Overview

Creatures are added to your game by name. It is important to consistently use this name in all locations. This wiki page will assume you will add a `unicorn`. But if you add a different creature, change where it says unicorn to the name of your creature instead.

To add a creature to your game these things are needed:

1. Place `unicorn.cfg` in the `CREATURES_LOCATION`.
2. Place `unicorn.zip` in the `CONFIGS_LOCATION`.
3. Add `UNICORN` to the `Creatures` list in `creature.cfg` in the `CONFIGS_LOCATION`.
4. Add a lair to `objects.cfg` in the `CONFIGS_LOCATION`.
5. Add the display name to the language specific String dat file in the `[strings]` location.
6. The unicorn needs to be added to the level script of every map you want it to appear on, in every campaign you want it.

Information on how files are stacked in keeperfx, can be found [here](https://github.com/dkfans/keeperfx/wiki/Custom-Configuration-files).

## Adding it to your game

If you add the creature to your game, instead of just your own map/campaign, and you update the game to the latest alpha you will need to repeat some of these steps. So best to avoid using Alpha patches is you do so.

1) From your download, find `unicorn.cfg` and place it into the `/creatrs/` folder inside your keeperfx directory. You can further edit this file to tweak the stats and abilities of the unicorn to your liking.
2) From your download, find `unicorn.zip` and place it into the `/fxdata/` folder inside your keeperfx directory. Do NOT unzip it further, keeperfx will read the zip file directly. This is the file where all Sprites (images) are stored.
3) Open `/fxdata/creature.cfg` with a text editor. Add the creature name in capitals to the end of the list of creatures. Like this:
```
Creatures = WIZARD BARBARIAN ARCHER MONK DWARFA KNIGHT AVATAR TUNNELLER WITCH GIANT FAIRY THIEF SAMURAI HORNY SKELETON TROLL DRAGON DEMONSPAWN FLY DARK_MISTRESS SORCEROR BILE_DEMON IMP BUG VAMPIRE SPIDER HELL_HOUND GHOST TENTACLE ORC FLOATING_SPIRIT TIME_MAGE DRUID BIRD MAIDEN SPIDERLING UNICORN
```
If you want to (also) add it to a specific campaign that already has custom creatures, find the `creature.cfg` specific to this campaign and add it there too/instead.
4) Open `/fxdata/objects.cfg` with a text editor and add the lair object to the bottom. If the object is provided with the download, use it. Otherwise it should be something like this:

```
[object250]
Name = LAIR_UNICORN
Genre = LAIR_TOTEM
AnimationID = UNICORN_LAIR
AnimationSpeed = 12
Size_XY = 0
Size_Z = 0
MaximumSize = 300
DestroyOnLava = 0
DestroyOnLiquid = 0
RelatedCreature = UNICORN
Health = 0
FallAcceleration = 0
LightUnaffected = 0
LightIntensity = 0
LightRadius = 0
LightIsDynamic = 0
DrawClass = 2
Persistence = 2
Immobile = 0
Properties = EXISTS_ONLY_IN_ROOM DESTROYED_ON_ROOM_CLAIM DESTROYED_ON_ROOM_PLACE
UpdateFunction = UPDATE_OBJECT_SCALE
```
Be sure the number in `[object250]`, in this example 250, is unique.

5) Download the [String editor](https://keeperfx.net/workshop/item/11/dungeon-keeper-string-editor) from the workshop. Use it to open `fxdata/gtext_eng.dat` in case you are playing in English, or another gtext file if you are not.

To this file, add the name of your choosing. This can be 'Unicorn' in your language, but it may also be 'Narwhal`, whatever you want to show up in game. Remember the number of the string you add.

Open `/fxdata/unicorn.cfg` with a text editor and find. `NameTextID = ` near the top. Put in the string number there.

6) Now decide which maps you want the unicorn to appear on. They need to be added to the creature pool of those maps, and be made available to the player.

If you want to add unicorns to Tickle, open `/campgns/keeporig/map00008.txt` with a text editor, and find the correct locations to add these 2 lines:
```
ADD_CREATURE_TO_POOL(UNICORN,10)

CREATURE_AVAILABLE(ALL_PLAYERS,UNICORN,1,0)
```
You can also open maps in the Unearth level editor and simply place down some unicorns.

## Adding it to your campaign

-add a creature.cfg, that has the new creatures in it to the map or campaign specific cfg folder. 
-add the creature.zip to your campaigns config Folder or attach it to the map as map00000.creature.zip
-add the creature specific cfg file to your "creatrs" Folder from your campaign or attach it to your mapfile
-add the lair object to the object.cfg from your campaigns configs Folder or attach it to your mapfile
-open and Change the string file with the Editor and Change the exact ID to the Creatures Name and attach it to your campaigns config file or attach it to your mapfile