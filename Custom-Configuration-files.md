## 1. Introduction

KeeperFX has several configuration(config) files that determine how everything works, from which creatures exist, what abilities they have to how fast chickens spawn in your library and what Powers cost for the Keeper. This together is the 'ruleset', and they can easily be edited with a text editor to make either your own game or levels you create to share with others function.

This page explains how to go about modifying the config files.

## 2. How config files get stacked.

Because there are huge amounts of config files, and KeeperFX is frequently expanded, we do not require each level to be bundled with all possible configurations. Instead the config files are 'stacked'. This means that there are high and low level config files. The highest level of config files is the KeeperFX defaults, which are the complete and full set of configurations.

One level lower would be config files for a Campaign or Level pack. These configurations do not need to be complete but only hold those files and settings that are different from the defaults.

A level further down is map specific config files. The settings in these will overwrite both the defaults and the campaign/pack specific config files. These are most useful however not for levels shared as 'Free levels', so as not being part of a pack or campaign.

The lowest level is the 'level script', which is part of the level itself. This overwrites all earlier settings, but quickly bloats your script. Use this for small tweaks or things that need to be modified partway through the level.

Key is that config files do not contain more information than needed, so that others can easily learn what is different, the files are easy to maintain and changes to KeeperFX over time do not break your maps.

## 3. Partial configs

This would be a complete bug.cfg file you could include with a campaign. Here a beetle can hold more gold and likes to train. All other configuration settings of the beetle will be taken from the default `/creatrs/bug.cfg`.

```ini
[attributes]
Name = BUG
GoldHold = 2500

[jobs]
PrimaryJobs = TRAIN
```

This would be a perfectly correct map03241.magic.cfg file, for a map with number 3241 where you want more expensive imps:
```ini
[power2]
Name = POWER_IMP
Cost = 600 600 600 600 600 600 600 600 600
```

The 'Name' field there is not required, but makes the file more readable. There is a tool that makes such files for you found [here](https://keeperfx.net/tools/kfx-cfg-diff).