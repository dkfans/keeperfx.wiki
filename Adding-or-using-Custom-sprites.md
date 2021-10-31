## Introduction

It's possible for users to add custom sprites (animations made from pictures) to KeeperFX.
Currently this is an unreleased feature and only available on development/alpha builds. They can be set to Objects only.

## Overview

Dungeon Keeper and KeeperFX use sprites from .dat files for all things in game, like Creatures, Objects, Traps and Projectiles. These are PNG images for every frame of animation, and when available, for each view direction too.

The custom sprites do not need to be merged into these .dat files, but can be bundled in .zip files, along with a json file that describe how these .png files make up the sprites.

### Creating a Custom Sprite

#### Finding or Creating a Model

#### Exporting the PNG files

#### Creating the JSON file

A JSON file needs to be created to explain to the game how the different png images come together to form a sprite. The easiest way would be to take an existing JSON file from another sprite and modify it for your custom sprite. A json file can be made with any text editor, but using an application that can validate them is recommended, as it's easy to miss a bracket or comma and have the entire file not work.

Enter all the filenames of the images making up the sprite into the json file, following this format:

```json5
[ // opening square bracket, for the entire file, needs closing up.
{ // opening curley bracket for each sprite you put in the zip. A comma after each one except the final one.
  "name": "CUSTOM_SPRITE_NAME", //The name given here will be used to assign the sprite to an object. May only use capitals.
  "rotatable": [false],  //Set to either true or false, when set to false the first direction is the only one to ever be shown.
  "fp_offset_x": 24, // set these values to find the exact point where the sprite is set the object. Usually you want the bottom middle of the image.
  "fp_offset_y": 95, // The offset can be set per sprite, but also per file. Then add these lines at the "file" level.
  "td_offset_x": 23,
  "td_offset_y": 83,
  "fp": [ // After the configuration settings, add all the directions of first person sprites. The 'fp' name is required, and the square bracket needs closing and a comma.
    [ // Square bracket for each direction. Front, Front Right, Right, Back Right, and Back in that order. A comma after each one except the last one. Non-rotatable sprites need only one direction.
      { // The list of the files for this direction, each file is an animation frame. If there's just one, the object does not animate. Again close each curly bracket with a comma except the last one.
        "file": "banner3fpfront0001.png"
      },
      {
        "file": "banner3fpfront0002.png"
      },
      {
        "file": "banner3fpfront0003.png"
      }
    ] //final direction, so no comma.
  ], // next view is comming, so you need a comma.
  "td": [ //The top down files added the same way as the fist person ones, but with unique file names.
    [
      {
        "file": "banner3tdfront0001.png"
      },
      {
        "file": "banner3tdfront0002.png"
      },
      {
        "file": "banner3tdfront0003.png"
      }
    ]
  ] //closing the final view.
} // End of the sprite. Add a comma here if a second one follows.
] // Closing the file
```
The json file gets zipped in with the image files, and now the sprite file is ready to be used.

### Using a Custom sprite on a map

When using a Custom sprite, first be sure it is installed properly. Do this by placing the zip file with the sprite in the \FXDATA to use it game wide, in the CONFIGS_LOCATION as specified in the campaign/mappack config file to use it campaign/mappack wide, or name the zip file e.g. map00440.zip and place it with the other files of map 440 to use it on that map only.
When the sprite is available for KeeperFX, the next step is to configure an object to use the new sprite instead of the default sprite.

#### Modifying an Object for a campaign or mappack

Objects in KeeperFX by default use sprites from the .dat file, defined on the AnimationID field for every object in objects.cfg. The default objects.cfg file can be found in the \fxdata folder, but if the campaign or map pack you want to use it on has custom configuration files defined, the settings in the campaign/pack specific objects.cfg will overwrite the default ones.

The objects.cfg file - like all .cfg bundled with KeeperFX can be edited with any text editor, like notepad++.

When for example you want to make the placeholder statue look like a banner, look for the object in object.cfg:
```
[object132]
Name = STATUE5
Genre = DECORATION
AnimationID = 958
```
Then update the AnimationID with the name of the Custom Sprite. If this name is not known to you, open the zip file of the custom sprite, open the json file inside with a text editor, and take the value after "name".
It should look something like this:

```
[object132]
Name = STATUE5
Genre = DECORATION
AnimationID = BANNER
```

When the sprite is rotatable, you could also set the wind direction of the object. Possible values here are: NORTH, NORTHEAST, EAST, SOUTHEAST, SOUTH, SOUTHWEST, WEST and NORTHWEST.
Add this direction with a colon attached to the AnimationID. This would look like this:

```
[object132]
Name = STATUE5
Genre = DECORATION
AnimationID = BANNER:SOUTHWEST
```
#### Changing an object with the Level Script on a single map

Using the [SET_OBJECT_CONFIGURATION](https://github.com/dkfans/keeperfx/wiki/New-and-Modified-Level-Script-Commands#set_object_configuration) script command it is possible to change the AnimationID as well. You can make this conditional on map progress. Define the AnimationID as described in the previous chapter.

An example level script:
```
REM We should have banners facing south
SET_OBJECT_CONFIGURATION(STATUE5, AnimationID, BANNER:SOUTH)
REM If the heroes are defeated, the banner should face north.
IF(PLAYER1,DUNGEON_DESTROYED >= 1)
  SET_OBJECT_CONFIGURATION(STATUE5, AnimationID, BANNER:NORTH)
ENDIF
```

You can change between different Custom and default sprites, and wind directions as often as you want, provided you remain within the regular script limits.

#### Bundled custom sprites

| *name* | *file* | *thumbnail* | *rotatable* | *animated* |
|:------- |:---------------- |:---------------- |:---------------- |:---------------- |
| BANNER <br> BANNER_NR | [banner.zip](https://keeperfx-loobinex.keeperklan.com/customsprites/banner.zip) | ![banner thumbnail](https://keeperfx-loobinex.keeperklan.com/customsprites/banner_thumb.png) | 5 sides <br> No | No |
| GIMLY <br> GIMLY_NR | [gimly.zip](https://keeperfx-loobinex.keeperklan.com/customsprites/gimly.zip) | ![gimly thumbnail](https://keeperfx-loobinex.keeperklan.com/customsprites/gimly_thumb.png) | 5 sides <br> No | No |
| GOLDEN_ARMOR <br> GOLDEN_ARMOR_NR | [goldenarmor.zip](https://keeperfx-loobinex.keeperklan.com/customsprites/goldenarmor.zip) | ![goldenarmor thumbnail](https://keeperfx-loobinex.keeperklan.com/customsprites/goldenarmor_thumb.png) | 5 sides <br> No  | No |
| WHITE_FLAG | [whiteflag.zip](https://keeperfx-loobinex.keeperklan.com/customsprites/whiteflag.zip) | ![whiteflag thumbnail](https://keeperfx-loobinex.keeperklan.com/customsprites/whiteflag_thumb.png) | No | Yes |
| WIND_BANNER <br> WIND_BANNER_NR | [windbanner.zip](https://keeperfx-loobinex.keeperklan.com/customsprites/windbanner.zip) | ![windbanner thumbnail](https://keeperfx-loobinex.keeperklan.com/customsprites/windbanner_thumb.png) | 5 sides <br> No | Yes |
