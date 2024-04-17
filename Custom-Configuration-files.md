## 1. Introduction

KeeperFX has several configuration(config) files that determine how everything works, from which creatures exist, what abilities they have to how fast chickens spawn in your library and what Powers cost for the Keeper. This together is the 'ruleset', and they can easily be edited with a text editor to make either your own game or levels you create to share with others function.

This page explains how to go about modifying the config files.

## 2. How config files get stacked.

Because there are huge amounts of config files, and KeeperFX is frequently expanded, we do not require each level to be bundled with all possible configurations. Instead the config files are 'stacked'. This means that there are high and low level config files. The highest level of config files is the KeeperFX defaults, which are the complete and full set of configurations.

One level lower would be config files for a Campaign or Level pack. These configurations do not need to be complete but only hold those files and settings that are different from the defaults.

A level further down is map specific config files. The settings in these will overwrite both the defaults and the campaign/pack specific config files. These are most useful however not for levels shared as 'Free levels', so as not being part of a pack or campaign.

The lowest level is the 'level script', which is part of the level itself. This overwrites all earlier settings, but quickly bloats your script. Use this for small tweaks or things that need to be modified partway through the level.