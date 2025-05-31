How to add custom Creatures:

First let's explain which 4 Things are needed:

1. Creature.zip file; located in fxdata/campaign specific cfg folder -> this is the file where all Sprites are stored
2. Creature.cfg; located in the creatrs Folder/Campaign specific creatures folder -> this is the creatures specific config file
3. Objects.cfg ; located in fxdata/campaign specific cfg folder -> in there you Need to add the Lair of the Creature as a new object at the very end of the list
4. the String dat file; located in fxdata/campaign specific cfg folder->  "gtext_eng.dat"- for example if you Play on english language, needs to be openend with the String Editor from the Workshop. Creature ID's for the String is in the creatures specific config File

How to add to the game:

there's two ways how to add a creature, first way is not recommended because the creature.cfg is overwritten everytime you update your Version.
If you do not update then this is the way to go:

-open the creature.cfg in the fxdata Folder and add the creatures Name in capital to the top of the list to the very end, see following example where i add the reaper:
Creatures = WIZARD BARBARIAN ARCHER MONK DWARFA KNIGHT AVATAR TUNNELLER WITCH GIANT FAIRY THIEF SAMURAI HORNY SKELETON TROLL DRAGON DEMONSPAWN FLY DARK_MISTRESS SORCEROR BILE_DEMON IMP BUG VAMPIRE SPIDER HELL_HOUND GHOST TENTACLE ORC FLOATING_SPIRIT TIME_MAGE DRUID BIRD MAIDEN SPIDERLING REAPER
-add the creature zip to your fxdata Folder
-add the creature specific cfg file to your "creatrs" Folder
-add the lair object to the object.cfg from fxdata Folder
-open and Change the string file with the Editor and Change the exact ID to the Creatures Name 

second way for mapmakers:

-add a creature.cfg, that has the new creatures in it to the map or campaign specific cfg folder. 
-add the creature.zip to your campaigns config Folder or attach it to the map as map00000.creature.zip
-add the creature specific cfg file to your "creatrs" Folder from your campaign or attach it to your mapfile
-add the lair object to the object.cfg from your campaigns configs Folder or attach it to your mapfile
-open and Change the string file with the Editor and Change the exact ID to the Creatures Name and attach it to your campaigns config file or attach it to your mapfile