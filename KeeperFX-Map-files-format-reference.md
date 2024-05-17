<h1><a name="mapfl_group_introduction">1.0 Introduction to map files</a></h1>

<p class="std">Levels in Dungeon Keeper are written in multiple files.
Storing a map in more than one file makes it easier to modify the map,
but also may lead to problems when copying it, renaming or sharing
with other people. Knowledge of what specific files do, and how they look
from inside is not crucial for the mapmaker. Mapmakers only need to know the
file type of the level script (.TXT file), which is explained in the <a href="https://github.com/dkfans/keeperfx/wiki/Level-Script-commands">Dungeon Keeper Script Commands Reference</a>.</p>

<br clear="all"/>

## Equivalent file types across map formats

KeeperFX can read maps in either KFX format or Classic format. The original Dungeon Keeper can only read maps in Classic format.

| Classic | KFX | Description
--- | --- | ---
apt | aptfx | Action Point file which defines location of action points that can be referenced by the script files.
clm | clm | Column file which determines the graphics for each subtile in the map.
dat | dat | Column Position Data file which determines the initial graphics at the start of the game.
|   | dat | Named map00xxx.lan.dat (where 'lan' is the language code), contains custom strings and translations.
inf | inf | Level Style file which specifies the landscape style/texture set used for the map (e.g. icy, ancient, etc).
lgt | lgtfx | Static Light file which provides extra fixed lighting effects in the map.
lif | lof | Level Info file, lif has only map number and name, while lof contains even more level metadata.
own | own | Ownership file which determines which player owns each subtile.
slb | slb | Slab file which determines the type of each map tile (e.g. earth, rock, room).
|  | slx | Map Style file which can set the tileset for individual slabs, overriding the .inf.
tng | tngfx | Thing file which is a list of objects/entities on the map such as items, creatures, traps, doors.
txt | txt  | Level Script file which controls victory conditions, AI behavior, room/creature availability, triggered events, and more.
wib | wib | Wibble file which determines which subtiles have special distortion/animation effects.
wlb | wlb | Water Lava Block file specifying the type of liquid (water or lava) present on each tile.

| Editor format | Description  
--- | ---
adi | Adikted editor project file containing custom data used by the Adikted editor.
une | Unearth editor project file containing custom data used by the Unearth editor.


<h2><a name="mapfl_intro_overview">1.1 Overview of map files</a></h2>

<p class="std">Levels are stored in .\Levels\ directory on Dungeon Keeper CD.
If you want to modify them and use the modified ones, you will have to copy
all the levels to your Dungeon Keeper directory.
See <a href="dk_editor_hdinst.htm">Mapmakers Installation Instructions</a> for details.</p>


<p class="std">Level 1 (the first level), consists of the following files:</p>

<pre class="snip">map00001.apt
map00001.clm
map00001.dat
map00001.doc
map00001.eff
map00001.flg
map00001.inf
map00001.lgt
map00001.old
map00001.ori
map00001.own
map00001.slb
map00001.tmn
map00001.tng
map00001.txt
map00001.vsn
map00001.wib
map00001.wlb</pre>

<p class="std">Not all of these files are required to play the map.
The crucial files are listed above. If you want to save disk space,
or publish the map in Internet, you only require those files:</p>

<pre class="snip">map00001.apt
map00001.clm
map00001.dat
map00001.inf
map00001.lgt
map00001.own
map00001.slb
map00001.tng
map00001.txt
map00001.wib
map00001.wlb</pre>

<p class="std">Rest of the files is not used by the game.
Note that if you're using ADiKtEd to modify the map files,
there may be another file in the list:</p>

<pre class="snip">map00001.adi</pre>

<p class="std">This file isn't used by the game, only by ADiKtEd.
If you're uploading level for end users, and the uploaded version
won't be edited anymore, then you may skip this file.</p>

<br clear="all"/>

<h2><a name="mapfl_rnc">1.2 RNC compression</a></h2>

<p class="std">Several of the Dungeon Keeper files are compressed with Rob Northern
Compression (RNC).  You can tell if a file is compressed, as the first three bytes
will be 'R' 'N' 'C'. The fourth byte is a 1 (as distinct from '1').</p>

<p class="std">There's a compressor/decompressor available to download in many places,
for example on Syndicate Series Unofficial Fan Site. Source code in C is available too.
There is also version of the decompression with graphical interface
in DKTools package.</p>

<br clear="all"/>

<h1><a name="mapfl_group_maplayout">2.0 Map layout files</a></h1>

<p class="std">.</p>

<br clear="all"/>

<h2><a name="mapfl_tiles">2.1 Tiles and subtiles</a></h2>

<p class="std">Each map is divided into 85x85 playing <b>tiles</b>, as seen on the map.
Each tile is sub-divided into 3x3 <b>subtiles</b> - look at
the game carefully, examining tiles, and trying to break them into
subtiles, and you'll see what I mean. I'll use the terminology above
extensively, be sure you understand what I mean.</p>

<br clear="all"/>

<h2><a name="mapfl_slb">2.2 Slab .SLB files</a></h2>

<ul>
<li class="std"><b>Size:</b> 2*85*85=14450</li>
<li class="std"><b>Required?:</b> Yes.</li>
<li class="std"><b>Description:</b> Determines type each tile is.</li>
<li class="std"><b>Format:</b> 85 lines of 85 tiles, each having a two byte entry.
Each entry only uses the first byte, the second byte being 0.</li>
<li class="std"><b>Notes:</b> None.</li>
</ul>

<p class="std">The .SLB file is basically main file of every map. It contains
information about map layout - says which subtile is places on which position.
The file consist of a two-byte entry for every map tile.</p>

<p class="std">Using .SLB file, the .CLM and .DAT files can be autogenerated.</p>

The exact slabs can be found in [terrain.cfg](https://github.com/dkfans/keeperfx/blob/master/config/fxdata/terrain.cfg)

<br clear="all"/>

<h2><a name="mapfl_own">2.3 Ownership .OWN files</a></h2>

<ul>
<li class="std"><b>Size:</b> (85*3+1)*(85*3+1)=65536</li>
<li class="std"><b>Required?:</b> Yes.</li>
<li class="std"><b>Description:</b> Determine ownership of tiles.</li>
<li class="std"><b>Notes:</b> I can't see why this is in subtile format when
only one byte (or 3 bits, in fact) is needed per tile.</li>
</ul>

<p class="std">The file has one byte corresponding to every subtile
on the map. It also defines the border subtiles, which are invisible.
Border subtiles are: one at start and one at end of every column/row,
so they are indexed 0 and 255.</p>

<p class="std">Here is the list of proper values as C defines:</p>

<pre class="snip">#define PLAYER0                0x00
#define PLAYER1                0x01
#define PLAYER2                0x02
#define PLAYER3                0x03
#define PLAYER_GOOD            0x04
#define PLAYER_UNSET           0x05</pre>

<p class="std"><b>Note:</b> All nine subtiles of every tile should be owned
by the same player.</p>

<br clear="all"/>

<h1><a name="mapfl_group_objlists">3.0 Object lists files</a></h1>

<p class="std">These files consists of number of entries followed by the list of entries.
 Every entry in such file has identical length.</p>

<p class="std">For objects which are placed on map, entries contain coordinates
 where the object is. Those coordinates are always stored in same form:</p>
<ul>
<li class="std"><b>For 2D coordinates:</b> 4 unsigned bytes: <b>sx tx sy ty</b><br/>
  The object is placed on a subtile <b>(tx,ty)</b> and its position within subtile is <b>(sx,sy)</b>.
  These are horizontal and vertical positions, counting from 0.
  The values can be also interpreted as two 16-bit values (words). In that case,
  every word stores global position in the map coordinate system.</li>
<li class="std"><b>For 3D coordinates:</b> 6 unsigned bytes: <b>sx tx sy ty sz tz</b><br/>
  The object is placed on a cube <b>(tx,ty,tz)</b> and its position within cube is <b>(sx,sy,sz)</b>.
  The values can be also interpreted as three 16-bit values (words). It's same as
  with 2D coordinates, only there's Z coord which is height. So, <b>tz</b> is the number
  of cubes above ground level (note there is usually one cube above ground level,
  forming a floor). There are up to eight cubes in total per subtile.
  The <b>sz</b> gives the height within the cube.
</li>
</ul>

<br clear="all"/>

<h2><a name="mapfl_tng">3.1 Thing .TNG files</a></h2>

<ul>
<li class="std"><b>Size:</b> 2+(21*number of entries)</li>
<li class="std"><b>Required?:</b> Yes.</li>
<li class="std"><b>Description:</b> List of "things" in the dungeon.</li>
<li class="std"><b>Format:</b><ul>
<li class="std">2 bytes: Number of 21 byte entries</li>
<li class="std">Each entry:
<ul>
<li class="std">[0]: Location inner-subtile X</li>
<li class="std">[1]: Location subtile X</li>
<li class="std">[2]: Location inner-subtile Y</li>
<li class="std">[3]: Location subtile Y</li>
<li class="std">[4]: Location inner-subtile Z</li>
<li class="std">[5]: Location subtile Z</li>
<li class="std">[6]: Thing type</li>
<li class="std">[7]: Thing subtype (eg creature race, trap type)</li>
<li class="std">[8]: Owner</li>
<li class="std">[9-20] 12 bytes: Type specific data</li>
</ul></ul>
<p class="std"><b>Notes:</b> A table of known values is below.</p>

<p class="std">Most of objects in Dungeon Keeper are things.
These are all objects which generate graphics effects with bitmap (2D) images.</p>

<p class="std">Things can have various "types". Each thing type has different features.
Here is a list of known types as C defines:</p>

<pre class="snip">#define THING_TYPE_NONE        0x00
#define THING_TYPE_ITEM        0x01
#define THING_TYPE_CREATURE    0x05
#define THING_TYPE_ROOMEFFECT  0x07
#define THING_TYPE_TRAP        0x08
#define THING_TYPE_DOOR        0x09</pre>

<p class="std">For every thing type, the meaning of some data is different:</p>

<ul>
<li class="std">Type 1=Item/decoration</li>
  <ul>
  <li class="std">11-12: Sensitive tile; usually y*85+x (y and x being the tile
  co-ordinates, <b>not</b> subtile). Value -1 (0xffff) means none.</li>
  </ul>
<li class="std">Type 5=Creature</li>
  <ul>
  <li class="std">14: Level-1 (eg 0 for a level 1 creature, 9 for level 10)</li>
  </ul>
<li class="std">Type 7=Room effect</li>
<li class="std">Type 8=Trap</li>
<li class="std">Type 9=Door</li>
  <ul>
  <li class="std">13: Orientation. 0=door in N/S passage, 1=door in E/W passage</li>
  <li class="std">14: Locks. 0=unlocked, 1=locked (note the spinning key above the
  door needs to be added as a .tng entry).</li>
  </ul>
</ul>

<p class="std">Item/decoration subtype values (numbers are decimal):</p>

<div class="embed">
<table style="width:100%;"><tr align=left>
<th>Num</th><th>Item</th><th>Num</th><th>Item</th><th>Num</th><th>Item</th>
</tr>
<tr><td>1</td><td>Barrel             </td><td>46</td><td>Chicken spell  </td><td>91</td><td>Increase level</td></tr>
<tr><td>2</td><td>Torch              </td><td>47</td><td>Destroy walls spell</td><td>92</td><td>Make safe</td></tr>
<tr><td>3</td><td>Gold Chest (500)   </td><td>48</td><td>Time bomb spell</td><td>93</td><td>Reveal hiddn world</td></tr>
<tr><td>4</td><td>Temple statue      </td><td>49</td><td>Hero gate      </td><td>94</td><td>Boulder trap box</td></tr>
<tr><td>5</td><td>Dungeon heart      </td><td>50</td><td>Spinning key 2 </td><td>95</td><td>Alarm trap box</td></tr>
<tr><td>6</td><td>Gold Pot (250)     </td><td>51</td><td>Armour         </td><td>96</td><td>Poison gas trapbx</td></tr>
<tr><td>7</td><td>Unlit torch        </td><td>52</td><td>Gold Hoarde 1  </td><td>97</td><td>Lightning trap bx</td></tr>
<tr><td>8</td><td>Statue w/o flame   </td><td>53</td><td>Gold Hoarde 2  </td><td>98</td><td>Word of Pwr trpbx</td></tr>
<tr><td>9</td><td>Growing Chicken    </td><td>54</td><td>Gold Hoarde 3  </td><td>99</td><td>Lava trap box</td></tr>
<tr><td>10</td><td>Chicken           </td><td>55</td><td>Gold Hoarde 4  </td><td>100</td><td>Trap Dummy 2</td></tr>
<tr><td>11</td><td>Hand of evil spell</td><td>56</td><td>Gold Hoarde 5  </td><td>101</td><td>Trap Dummy 3</td></tr>
<tr><td>12</td><td>Create imp spell  </td><td>57</td><td>Wizard Lair    </td><td>102</td><td>Trap Dummy 4</td></tr>
<tr><td>13</td><td>Must obey spell   </td><td>58</td><td>Barbarian Lair </td><td>103</td><td>Trap Dummy 5</td></tr>
<tr><td>14</td><td>Slap spell        </td><td>59</td><td>Archer Lair    </td><td>104</td><td>Trap Dummy 6</td></tr>
<tr><td>15</td><td>Sight of evil spell</td><td>60</td><td>Monk Lair      </td><td>105</td><td>Trap Dummy 7</td></tr>
<tr><td>16</td><td>Call to arms spell</td><td>61</td><td>Dwarfa Lair    </td><td>106</td><td>Door Wood box</td></tr>
<tr><td>17</td><td>Cave in spell     </td><td>62</td><td>Knight Lair    </td><td>107</td><td>Door Brace box</td></tr>
<tr><td>18</td><td>Heal creature spell</td><td>63</td><td>Avatar Lair    </td><td>108</td><td>Door Steel box</td></tr>
<tr><td>19</td><td>Hold audience spell</td><td>64</td><td>Tunneller Lair </td><td>109</td><td>Door Magic box</td></tr>
<tr><td>20</td><td>Lightning spell   </td><td>65</td><td>Witch Lair     </td><td>110</td><td>Workshop Item</td></tr>
<tr><td>21</td><td>Speed creature spell</td><td>66</td><td>Giant Lair     </td><td>111</td><td>Heart flame(red)</td></tr>
<tr><td>22</td><td>Protect creatr spell</td><td>67</td><td>Fairy Lair     </td><td>112</td><td>Disease</td></tr>
<tr><td>23</td><td>Conceal creatr spell</td><td>68</td><td>Thief Lair     </td><td>113</td><td>Scavenger eye</td></tr>
<tr><td>24</td><td>Null1             </td><td>69</td><td>Samurai Lair   </td><td>114</td><td>Workshop machine</td></tr>
<tr><td>25</td><td>Null2             </td><td>70</td><td>Horny Lair     </td><td>115</td><td>Guard Flag(red)</td></tr>
<tr><td>26</td><td>Anvil             </td><td>71</td><td>Skeleton Lair  </td><td>116</td><td>Guard Flag(blue)</td></tr>
<tr><td>27</td><td>Prison bar        </td><td>72</td><td>Goblin Lair    </td><td>117</td><td>Guard Flag(green)</td></tr>
<tr><td>28</td><td>Candlestick       </td><td>73</td><td>Dragon Lair    </td><td>118</td><td>Guard Flag(yellow)</td></tr>
<tr><td>29</td><td>Gravestone        </td><td>74</td><td>Demonspawn Lair</td><td>119</td><td>Flagpost</td></tr>
<tr><td>30</td><td>Horny Statue      </td><td>75</td><td>Fly Lair       </td><td>120</td><td>Heart flame(blue)</td></tr>
<tr><td>31</td><td>Training post     </td><td>76</td><td>Dark Mistress Lair</td><td>121</td><td>Heart flame(green)</td></tr>
<tr><td>32</td><td>Torture spike     </td><td>77</td><td>Sorceror Lair  </td><td>122</td><td>Heart flame(yellw)</td></tr>
<tr><td>33</td><td>Temple Spangle    </td><td>78</td><td>Bile Demon Lair</td><td>123</td><td>Power Sight</td></tr>
<tr><td>34</td><td>Potion1           </td><td>79</td><td>Imp Lair       </td><td>124</td><td>Power Lightning</td></tr>
<tr><td>35</td><td>Potion2           </td><td>80</td><td>Bug Lair       </td><td>125</td><td>Torturer</td></tr>
<tr><td>36</td><td>Potion3           </td><td>81</td><td>Vampire Lair   </td><td>126</td><td>Orc Lair</td></tr>
<tr><td>37</td><td>Power hand        </td><td>82</td><td>Spider Lair    </td><td>127</td><td>Power Hand Gold</td></tr>
<tr><td>38</td><td>Power hand grab   </td><td>83</td><td>Hell Hound Lair</td><td>128</td><td>Spinning Coin</td></tr>
<tr><td>39</td><td>Power hand whip   </td><td>84</td><td>Ghost Lair     </td><td>129</td><td>Statue 2</td></tr>
<tr><td>40</td><td>Chicken stable    </td><td>85</td><td>Tentacle Lair  </td><td>130</td><td>Statue 3</td></tr>
<tr><td>41</td><td>Chicken wobble    </td><td>86</td><td>Reveal map     </td><td>131</td><td>Statue 4</td></tr>
<tr><td>42</td><td>Chicken crack     </td><td>87</td><td>Resurrect creatre</td><td>132</td><td>Statue 5</td></tr>
<tr><td>43</td><td>Gold (200)        </td><td>88</td><td>Transfer creature</td><td>133</td><td>Statue 6</td></tr>
<tr><td>44</td><td>Spinning key      </td><td>89</td><td>Steal hero     </td><td>134</td><td>Armageddon Spell</td></tr>
<tr><td>45</td><td>Disease spell     </td><td>90</td><td>Multiply creatres</td><td></td></tr>
</table>
</div>

<p class="std">Creature subtype values (numbers are hexadecimal):</p>

<div class="embed">
<table style="margin-left: auto; margin-right: auto;">
<tr align=left>
<th>Number (hex)</th><th>Creature</th>
<th>Number (hex)</th><th>Creature</th>
</tr>
<tr><td>1</td><td>Wizard</td>
<td>11</td><td>Dragon</td></tr>
<tr><td>2</td><td>Barbarian</td>
<td>12</td><td>Demon spawn</td></tr>
<tr><td>3</td><td>Archer</td>
<td>13</td><td>Fly</td></tr>
<tr><td>4</td><td>Monk</td>
<td>14</td><td>Dark Mistress</td></tr>
<tr><td>5</td><td>Dwarf</td>
<td>15</td><td>Warlock</td></tr>
<tr><td>6</td><td>Knight</td>
<td>16</td><td>Bile demon</td></tr>
<tr><td>7</td><td>Avatar</td>
<td>17</td><td>Imp</td></tr>
<tr><td>8</td><td>Tunneller</td>
<td>18</td><td>Beetle</td></tr>
<tr><td>9</td><td>Witch</td>
<td>19</td><td>Vampire</td></tr>
<tr><td>a</td><td>Giant</td>
<td>1a</td><td>Spider</td></tr>
<tr><td>b</td><td>Fairy</td>
<td>1b</td><td>Hell hound</td></tr>
<tr><td>c</td><td>Thief</td>
<td>1c</td><td>Ghost</td></tr>
<tr><td>d</td><td>Samurai</td>
<td>1d</td><td>Tentacle</td></tr>
<tr><td>e</td><td>Horned Reaper</td>
<td>1e</td><td>Orc</td></tr>
<tr><td>f</td><td>Skeleton</td>
<td>1f</td><td>Floating spirit</td></tr>
<tr><td>10</td><td>Troll</td></tr>
</table>
</div>

<p class="std">Room effect subtype values</p>

<div class="embed">
<table style="margin-left: auto; margin-right: auto;"><tr align=left>
<th>Number (hex)</th><th>Effect</th></tr>
<tr><td>2</td><td>Dripping water</td></tr>
<tr><td>4</td><td>Dry ice</td></tr>
</table>
</div>

<p class="std">Trap values</p>

<div class="embed">
<table style="margin-left: auto; margin-right: auto;"><tr align=left>
<th>Number (hex)</th><th>Trap</th></tr>
<tr><td>1</td><td>Boulder</td></tr>
<tr><td>2</td><td>Alarm</td></tr>
<tr><td>3</td><td>Poison gas</td></tr>
<tr><td>4</td><td>Lightning</td></tr>
<tr><td>5</td><td>Word of Power</td></tr>
<tr><td>6</td><td>Lava</td></tr>
</table>
</div>

<p class="std">Door subtype values</p>

<div class="embed">
<table style="margin-left: auto; margin-right: auto;"><tr align=left>
<th>Number (hex)</th><th>Door</th></tr>
<tr><td>1</td><td>Wooden</td></tr>
<tr><td>2</td><td>Braced</td></tr>
<tr><td>3</td><td>Iron</td></tr>
<tr><td>4</td><td>Magic</td></tr>
</table>
</div>

<br clear="all"/>

<h2><a name="mapfl_apt">3.2 Action point .APT files</a></h2>

<ul>
<li class="std"><b>Size:</b> 4+8*(number of entries)
<li class="std"><b>Required?:</b> Yes.
<li class="std"><b>Description:</b> Gives location of action points for
reference in <a href="#mapfl_txt">script (.txt)</a> files.</li>
<li class="std"><b>Format:</b><ul>
<li class="std">4 bytes: Number of 8 byte entries.</li>
<li class="std">Each entry:
<ul>
<li class="std">[0]: Location inner-subtile X</li>
<li class="std">[1]: Location subtile X</li>
<li class="std">[2]: Location inner-subtile Y</li>
<li class="std">[3]: Location subtile Y</li>
<li class="std">[4-5] 2 bytes: Range</li>
<li class="std">[6-7] 2 bytes: Action point number (points are usually in order, but
they don't have to be).</li>
</ul></ul>
<li class="std"><b>Notes:</b> None.</li>
</ul>

<p class="std">This file defines action points. After the four-byte header,
there comes a list of 8-byte action points.</p>

<br clear="all"/>

<h2><a name="mapfl_lgt">3.3 Static light .LGT files</a></h2>

<ul>
<li class="std"><b>Size:</b>4+(20*number of entries)</li>
<li class="std"><b>Required?:</b> Yes.</li>
<li class="std"><b>Description:</b> Provides extra lighting.</li>
<li class="std"><b>Format:</b><ul>
<li class="std">4 bytes: Number of 20 byte entries.</li>
<li class="std">Each entry:<ul>
<li class="std">[0-1] 2 bytes: Range</li>
<li class="std">[2]: Light intensity</li>
<li class="std">[3-9] 7 bytes: Unknown</li>
<li class="std">[10]: Location inner-subtile X</li>
<li class="std">[11]: Location subtile X</li>
<li class="std">[12]: Location inner-subtile Y</li>
<li class="std">[13]: Location subtile Y</li>
<li class="std">[14]: Location inner-subtile Z</li>
<li class="std">[15]: Location subtile Z</li>
<li class="std">[16-17] 2 bytes: Unknown.</li>
<li class="std">[18-19] 2 bytes: Always -1 (0xffff).</li>
</ul></li></ul></li>
</ul>

<p class="std">The LGT file defines lights which, unlike torches, cannot
be destroyed. It should be put in centre of large rooms and on lava.</p>


## 3.4 Extended thing .TNGFX files

<ul>
<li class="std"><b>Required?:</b> For KeeperFX features.</li>
<li class="std"><b>Description:</b> A more powerful alternative to TNG files.</li>
<li class="std"><b>Format:</b> Toml text file</li>
</ul>
TODO

## 3.5 Extended static light .LGTFX files

<ul>
<li class="std"><b>Required?:</b> For KeeperFX features.</li>
<li class="std"><b>Description:</b> A more powerful alternative to LGT files.</li>
<li class="std"><b>Format:</b> Toml text file</li>
</ul>
TODO

## 3.6 Extended action point .APTFX files

<ul>
<li class="std"><b>Size: </b>4+4+(AptEntrySize*Number of APT entries)</li>
<li class="std"><b>Required?:</b> For KeeperFX features.</li>
<li class="std"><b>Description:</b> A more powerful alternative to APT files.</li>
<li class="std"><b>Format:</b> Toml text file</li>
</ul>
TODO

<br clear="all"/>

<h1><a name="mapfl_group_levgraphics">4.0 Level graphics files</a></h1>

<p class="std">.</p>

<br clear="all"/>

<h2><a name="mapfl_cube">4.1 Making a world using cubes</a></h2>

<p class="std">Graphic on every <b>subtile</b> can be called <b>column</b>.
Every column consists of textured <b>cubes</b>, put one on another.
Typically, the tall columns (like rock, gems, earth...) are built using 5 cubes
and a base block (which is the lowest cube).</p>

<br clear="all"/>

<h2><a name="mapfl_inf">4.2 Level style .INF files</a></h2>

<ul>
<li class="std"><b>Size:</b> 1</li>
<li class="std"><b>Required?:</b> Yes.</li>
<li class="std"><b>Description:</b> Specifies the landscape style, or in other words,
texture file number (making the dungeon icy, for instance).</li>
<li class="std"><b>Format:</b> Always 1 byte, which is a 0 for all but the
following maps:<ul>
<li class="std">01 for maps 13, 14, 15, 16, 17, 104</li>
<li class="std">02 for maps 9, 10</li>
<li class="std">03 for maps 19, 20</li>
</ul></li>
<li class="std"><b>Notes:</b> There are more textures available in Deeper Dungeons.</li>
</ul>

<p class="std">The single byte defines texture number. Short description
of available textures:</p>

<div class="embed">
<table style="margin-left: auto; margin-right: auto;"><tr align=left>
<th>Number</th><th>Texture</th></tr>
<tr><td>1</td><td>
<b>Standard texture</b><br/>
Used in most of original campaign maps.
</td></tr>
<tr><td>2</td><td>
<b>Ancient texture</b><br/>
This one has brighter walls than
the first. Walls have Aztec
drawings on these testures.
</td></tr>
<tr><td>3</td><td>
<b>Winter texture</b><br/>
Walls with snow and ice drawings
representing snow drops.
</td></tr>
<tr><td>4</td><td>
<b>Snake Key texture</b><br/>
Walls with key of life and snake.
The wall brick is brown in this
texture, not red like on standard
one.
</td></tr>
<tr><td>5</td><td>
<b>Stone Face texture</b><br/>
Rough walls with red eyed face on.
The walls are bright on this
texture, nearly yellow.
</td></tr>
<tr><td>6</td><td>
<b>Big Breasts texture</b><br/>
The woman reliefs on these textures
have bigger breasts than standard.
</td></tr>
<tr><td>7</td><td>
<b>Rough Ancient texture</b><br/>
Texture with ancient relief theme
and rougher earth.
</td></tr>
<tr><td>8</td><td>
<b>Skull Relief texture</b><br/>
On this texture walls are brighter
than standard, and reliefs are
representing skulls of various size.
</td></tr>
</table>
</div>

<br clear="all"/>

<h2><a name="mapfl_clm">4.3 Column .CLM files</a></h2>

<ul>
<li class="std"><b>Size:</b> 49160</li>
<li class="std"><b>Required?:</b> Yes.</li>
<li class="std"><b>Description:</b>Along with the <a href="#mapfl_dat">.dat</a>
 file, this determines the graphics for the level. Each entry gives
 the data for a subtile.</li>
<li class="std"><b>Format:</b></li>
  <ul>
  <li class="std">8 bytes: Number of 24 byte entries (always 2048).</li>
  <li class="std">Each entry:</li>
  <ul>
    <li>24 bytes:</li>
    <li>0-1: Use - Counter of the column uses for non-permanent columns;
      For permanent colums, this value has an offset.</li>
    <li>2: Byte with bitfields:</li>
    <ul>
      <li>Bit 0: Permanent - if set, the column is never overwritten</li>
      <li>Bits 1-3: Lintel (unknown)</li>
      <li>Bits 4-7: Height - in subtiles; proper values are 0..7</li>
    </ul>
    </li>
    <li class="std">3-4: Solidmask - appears to be a bitmask for which
      of the cubes are non-zero, with the lowest cube being represented by
      the least significant bit.</li>
    <li class="std">5-6: BaseTexture - determines the very lowest level
      (below the lowest cube). This number refers to a texture directly, and not to a cube
      This entry is mostly useful for water, lava, and hatcheries.</li>
    <li class="std">7: Orientation (always 0)</li>
    <li class="std">8-23: Cubes - there are 8 cubes, each having a 2 byte entry.
      The first cube usually forms the floor, etc, up to the ceiling.</li>
    </ul>
  </ul>
  <li class="std"><b>Notes:</b> .dat entries are pointers into this file.</li>
</ul>

cubes can be found in [cubes.cfg](https://github.com/dkfans/keeperfx/blob/master/config/fxdata/cubes.cfg)



<p class="std">In the
original levels (and Unded ones, IIRC), only used subtiles have non-zero 
.clm entries. Adikted generates a standard .clm file, as this is much
easier and has very few drawbacks as far as I can see. The table
below gives (most of!) the values I know about. I haven't been
particularly rigorous generating this table, but I'll add to it when
I find some time. I've taken this entirely from my own source code
(which in turn took most values from observations of original DK
levels). Some cubes are used in several places; I've usually only
put one use below. In the future, I hope to be able to show a picture of
what each cube looks like (only one face is used, it's just
rotated).</p>

<br clear="all"/>

<h2><a name="mapfl_dat">4.4 Column position data .DAT files</a></h2>

<ul>
<li class="std"><b>Size:</b> 2*(85*3+1)*(85*3+1)=131072</li>
<li class="std"><b>Required?:</b> Yes.</li>
<li class="std"><b>Description:</b> Determines the graphics at the start of 
the game. When new areas are dug out or rooms are changed, 
computer automatically generates different graphics for these 
areas, but otherwise everything is in this file.</li>
<li class="std"><b>Format:</b> Subtile map format, with 2 bytes per entry.</li>
<li class="std"><b>Notes:</b> None.</li>
</ul>

<p class="std">The file has two bytes corresponding to every subtile on the map.
It also defines the border subtiles, which are invisible.
Border subtiles are: one at start and one at end of every column/row,
so they are indexed 0 and 255.</p>

<p class="std">If you treat the value for a subtile as a signed
integer, and take the absolute value (or rather, just reverse the
sign - I've never seen a positive one), you get the entry number in
the <a href="#mapfl_clm">.clm</a> file.</p>

<p class="std"><b>How visibility is calculated:</b><br/>
At the start of the game, a square is visible to a player if either
it is owned by them or it is possible to reach that square from the
dungeon heart without going through walls.</p>

<br clear="all"/>

<h2><a name="mapfl_wib">4.5 Wibble .WIB files</a></h2>

<ul>
<li class="std"><b>Size:</b> 65536</li>
<li class="std"><b>Required?:</b> Yes.</li>
<li class="std"><b>Description:</b> Determines which subtiles are animated.</li>
<li class="std"><b>Format:</b> Subtile map with single byte entries.
Each byte is 00, 01, or 02:<ul>
<li class="std">00: Display the subtile without any change</li>
<li class="std">01: Skew the subtile slightly (default)</li>
<li class="std">02: Animate the subtile</li>
</ul></li>
<li class="std"><b>Notes:</b> Don't think individual subtiles can be animated...
putting one animated subtile in a load of non-animated ones makes no difference.</li>
</ul>

<p class="std">The file has one byte corresponding to every subtile on the map.
It also defines the border subtiles, which are invisible.
Border subtiles are: one at start and one at end of every column/row,
so they are indexed 0 and 255.</p>

<br clear="all"/>

<h2><a name="mapfl_wlb">4.6 Water/Lava Block .WLB files</a></h2>

<ul>
<li class="std"><b>Size:</b> 85*85=7225</li>
<li class="std"><b>Required?:</b> No.</li>
<li class="std"><b>Description:</b> Determines type of liquid each tile is.</li>
<li class="std"><b>Format:</b> 85 lines of 85 tiles, each having one byte entry.</li>
<li class="std"><b>Notes:</b> None.</li>
</ul>

<p class="std">Water and Lava Block files are used to mark where
on the map the water and lava is located. Normally, liquid blocks
are defined in SLB file. But if you will put a bridge over
the water or lava, the information about what it really was
is stored here.</p>

<br clear="all"/>

<h2><a name="mapfl_slx">4.7 map style .SLX files</a></h2>

<ul>
<li class="std"><b>Size:</b> 85*85=7225</li>
<li class="std"><b>Required?:</b> No.</li>
<li class="std"><b>Description:</b> Determines type of mapstyle each tile is.</li>
<li class="std"><b>Format:</b> 85 lines of 85 tiles, each having one byte entry.</li>
<li class="std"><b>Notes:</b> Fx specific</li>
</ul>

<p class="std">contains the tileset used for individual slabs, overwrites what's in the .INF, same data but 1 byte for each slab instead of for whole map </p>

<br clear="all"/>

<h1><a name="mapfl_group_scriptfiles">5.0 Script files</a></h1>

<br clear="all"/>

<h2><a name="mapfl_txt">5.1 Level script .TXT files</a></h2>


* <b>Size:</b> Varies.
* <b>Required?:</b> Yes.
* <b>Description:</b> Level script which determines victory
 conditions, enemy keepers actions, training mode, etc.
* <b>Format:</b> Text file.
* <b>Notes:</b> Description of the language can be found in
* <a href="dk_scripting_ref.htm">Script Commands Reference</a>.


<p class="std">This is a pretty simple scripting language.
There are no loops or jumps, and condition testing is very basic.
There are only three statement forms - conditions, commands, and condition terminators.
Conditions are naturally nested, but that's about as complicated as it gets.</p>

<p class="std">Each line contains a single instruction. Whitespace in the form of
spaces and tabs is ignored. Comments begin with <b>REM</b>.
All unconditional commands (ie ones outside any condition statements) are executed
at the beginning of the game, then ignored.
All conditions are checked at regular intervals.</p>

<br clear="all"/>

<h2><a name="mapfl_lua">5.2 Level script .LUA files</a></h2>

* **Size:** Varies.
* **Required?:** No.
* **Description:** More advanced script
* **Format:** Text file.
* **Notes:** KeeperFx specific.

This is a more advanced scripting language and supports all stuff a full programing language
harder to use, but also more powerfull then the .txt scripts
both can be used together on the same map
the specific dialect used by keeperFx is luau about wich more info can be found here https://luau-lang.org/
wich is based on lua 5.1 for wich documentation can be found here http://www.lua.org/manual/5.1/manual.html
currently in early stages, documentation coming when more mature

<br clear="all"/>


<h1><a name="mapfl_group_levinfo">6.0 Level Info files</a></h1>

<h2><a name="mapfl_lif">6.1 .LIF</a></h2>

<p class="std">contains the map number (bit redundant given that this is already in the filename) followed by a semicolon and then the name of the map</p>

<br clear="all"/>

<h2><a name="mapfl_lof">6.2 .LOF</a></h2>

this is an FX specific alternative for the lif file which can contain more info then just the mapname

* NAME_TEXT: the name of the level
* NAME_ID: translatable id of the level name which can overwrite NAME_TEXT in the language of the game
* ENSIGN_POS: position of the flag on the overview map
* ENSIGN_ZOOM
* PLAYERS: number of player the map supports for multiplayer maps
* OPTIONS: currently ony option is TUTORIAL to change the ensign to one with a T
* SPEECH: the speech before and after the map for campaigns
* LAND_VIEW
* KIND
  SINGLE
  MULTI
  BONUS
  EXTRA
  FREE
* AUTHOR
* DESCRIPTION
* DATE
* MAPSIZE: size of the map in tiles, default is 85 85

<h1><a name="mapfl_group_scriptfiles">7.0 Editor files</a></h1>

<p class="std">These are files specific to 1 editor and cannot be used by the game or any other editor.
Using these file, these generally contain stuff not stored in the other files but that the editor needs
 to make sense of it such as Custom Columns.</p>

<br clear="all"/>

<h2><a name="mapfl_adi">7.1 Adikted script .ADI files</a></h2>

<p class="std">This is a text file which contains ADiKtEd script for
levels which were edited using ADiKtEd. The script stores commands
which are specific to ADiKtEd and cannot be used by the game or any other editor.
Using this file, ADiKtEd can support some special functions, which were
originally not supported by the game, such as Graffiti or Custom Columns.</p>

<br clear="all"/>

<h2><a name="mapfl_une">7.2 Unearth .UNE files</a></h2>

<p class="std">For unearth this is a binary file</p>

<br clear="all"/>

<h1><a name="mapfl_group_unusedfiles">8.0 Misellanous/unused files</a></h1>


<h2><a name="mapfl_flg">8.3 Tile flags .FLG files</a></h2>
<ul>
<li><b>Size:</b> 131072</li>
<li><b>Required?:</b> Probably - doesn't exist for map 80.</li>
<li><b>Description:</b> Unknown.</li>
<li><b>Format:</b> Subtile map with 2 byte entries. High byte of each entry is 0.</li>
<li><b>Notes:</b> No idea what it does yet. On first map, seems to
be very similar to the slab file (when you've changed the format and
key) but the path to the North/North West of the dungeon heart is in
the wrong place. All rooms seem to have a distinguishing byte or so
in the bottom right corner. Could this be an old slab format?</li>
</ul>

<p class="std">.</p>

<br clear="all"/>




<h1><a name="mapfl_credits">9.0 Credits</a></h1>

<p class="std"><b>Documentation creator:</b> Tomasz Lis</p>

<p class="std"><b>Used information provided by:</b> Jon Skeet</p>

<br clear="all"/>

<h1><a name="mapfl_changelog">10.0 Changes log</a></h1>

<h4>Version 1.1</h4>
<ul>
<li class="std">Added more content; still much to do</li>
<li class="std">Fixed .WLB explanation</li>
<li class="std">Added position format explanation in object list files</li>
</ul>

<h4>Version 1.0</h4>
<ul>
<li class="std">First reference, by Tomasz Lis</li>
<li class="std">Used materials from Jon Skeet's webpage</li>
</ul>

<br clear="all"/>

<h1><a name="mapfl_refs">9.0 References</a></h1>

<ol>
<li class="std"><a href="index.htm">Dungeon Keeper Mapmaker's Documentation</a></li>
<li class="std"><a href="dk_scripting_ref.htm">Dungeon Keeper Script Commands Reference</a></li>
</ol>

<br clear="all"/>

</body>
</html>