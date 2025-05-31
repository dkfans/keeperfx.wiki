## Introduction

This page will explain how to add a downloaded creature to your game. Do this if:  
a) You're a mapmaker and want to include a new creature on your map.  
b) You just like a creature and you want to include it in your own game.  

In case of scenario B, please consider downloading a map with this creature already included instead. If you dismiss this option, please read on.

## Overview

Creatures are added to your game by name. It is important to consistently use this name in all locations. This wiki page will assume you will add a `unicorn`. But if you add a different creature, change where it says unicorn to the name of your creature instead.

To add a creature to your game these things are needed:

1. Place `unicorn.cfg` in the `CREATURES_LOCATION`. Default is the `/creatrs/` folder. This is the creatures specific config file.
2. Place `unicorn.zip` in the `CONFIGS_LOCATION`. Default is your `/fxdata/` folder. This is the file where all Sprites (images) are stored.
3. Add `UNICORN` to the `Creatures` list in `creature.cfg` in the `CONFIGS_LOCATION`.
4. Add a lair to `objects.cfg` in the `CONFIGS_LOCATION`.
5. The display name in the language specific String dat file in the `[strings]` location. Default is `/fxdata/` too. This is so the name is displayed ingame.
6. The unicorn needs to be added to the level script of every map you want it to appear on, in every campaign you want it.

## Adding it to your game

there's two ways how to add a creature, first way is not recommended because the creature.cfg is overwritten everytime you update your Version.
If you do not update then this is the way to go:

-open the creature.cfg in the fxdata Folder and add the creatures Name in capital to the top of the list to the very end, see following example where i add the reaper:
`Creatures = WIZARD BARBARIAN ARCHER MONK DWARFA KNIGHT AVATAR TUNNELLER WITCH GIANT FAIRY THIEF SAMURAI HORNY SKELETON TROLL DRAGON DEMONSPAWN FLY DARK_MISTRESS SORCEROR BILE_DEMON IMP BUG VAMPIRE SPIDER HELL_HOUND GHOST TENTACLE ORC FLOATING_SPIRIT TIME_MAGE DRUID BIRD MAIDEN SPIDERLING REAPER`
-add the creature zip to your fxdata Folder
-add the creature specific cfg file to your "creatrs" Folder
-add the lair object to the object.cfg from fxdata Folder
-open and Change the string file with the Editor and Change the exact ID to the Creatures Name 

## Adding it to your campaign

-add a creature.cfg, that has the new creatures in it to the map or campaign specific cfg folder. 
-add the creature.zip to your campaigns config Folder or attach it to the map as map00000.creature.zip
-add the creature specific cfg file to your "creatrs" Folder from your campaign or attach it to your mapfile
-add the lair object to the object.cfg from your campaigns configs Folder or attach it to your mapfile
-open and Change the string file with the Editor and Change the exact ID to the Creatures Name and attach it to your campaigns config file or attach it to your mapfile