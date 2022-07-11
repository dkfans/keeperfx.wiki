In Dungeon Keeper there are several texture sets available. After the default the one that is best known is the snow texture in some campaign maps. Dungeon Keeper came with 8 textures sets, and KeeperFX can handle custom sets as well. This page describes how to make additional texture sets.

![adikted screenshot texture page](https://user-images.githubusercontent.com/13840686/110346937-5d7a1700-8030-11eb-96ad-4a7da41b04fd.png)

In short the process works like this:

1. Download the KeeperFX Source and GFX files.
2. Copy a texture set and edit the images inside it with an image editor until it looks like you want it to look.
3. Compile the images into a .dat file that the game can use.

TODO: Explain each of the 3 steps and attach the base template.
In the meantime, this file contains everything you need (to know): [Custom_Pack_Documentation.zip](https://github.com/dkfans/keeperfx/files/6102685/Custom_Pack_Documentation.zip)

## Unearth

Alternatively, you can use [Unearth](https://rainlizard.itch.io/unearth)'s features to create a texture set.
In your Dungeon Keeper `/data/` directory each texture map file (`/data/tmapa000.dat`, `/data/tmapa001.dat`, etc) corresponds to a different texture map, they contain all images compressed into one file. Let's build one.

<img width="311" alt="1l" src="https://user-images.githubusercontent.com/15337628/178173563-be127af4-2579-42f7-87b2-3260e63b3068.png">
<br><img width="334" alt="2l" src="https://user-images.githubusercontent.com/15337628/178173573-04f51520-4944-4dd5-a22b-a2fb2e03aabf.png">

Click the first button `Convert tmapa*.dat file to filelist pack` and select `tmapa000.dat` in your DK's `/data/` directory to use as a base for editing. A list of .PNG files will be extracted into a folder on your hard drive (to: `/Unearth/textures/pack000/`), you can now edit them like this in your favourite image editor.

Click the second button `Load filelist pack` and find the `filelist_tmapa000.txt` file that was extracted (`/Unearth/textures/filelist_tmapa000.txt`). Load this .txt file as a filelist pack and your window will now look like this:

<img width="335" alt="3l" src="https://user-images.githubusercontent.com/15337628/178173346-35d1a83b-6184-4394-b369-de9ace8ed785.png">

The bottom export button is now available to be used. Any edits you make to your .PNG files will be exported into this tmapa file. Keep in mind Dungeon Keeper can only use texture map files if they're in Dungeon Keeper's `/data/` directory, so export them there. Unearth will detect any new files there and allow you to set your Dungeon Style to them in Map Settings.