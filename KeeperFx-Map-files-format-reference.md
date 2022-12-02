
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Transitional//EN">
<html>
<head>
  <meta http-equiv="Content-Type" content="text/html; charset=us-ascii" />
  <title>Dungeon Keeper Map Files Format Reference</title>
  <link rel="stylesheet" type="text/css" href="dk_docs_style.css" />
</head>

<body lang="EN">

<p class="main_title">Dungeon Keeper Map&nbsp;Files Format Reference v1.1</p>

<p class="main_subtitle">Created by fans</p>

<br clear="all"/>

<h1><a name="manual_toc">Contents</a></h1>

<p class="toc1">Contents</p>
<p class="toc1"><a href="#mapfl_group_introduction">1.0 Introduction to map files</a></p>
<p class="toc2"><a href="#mapfl_intro_overview">1.1 Overview of map files</a></p>
<p class="toc2"><a href="#mapfl_rnc">1.2 RNC compression</a></p>

<p class="toc1"><a href="#mapfl_group_maplayout">2.0 Map layout files</a></p>
<p class="toc2"><a href="#mapfl_tiles">2.1 Tiles and subtiles</a></p>
<p class="toc2"><a href="#mapfl_slb">2.2 Slab .SLB files</a></p>
<p class="toc2"><a href="#mapfl_own">2.3 Ownership .OWN files</a></p>

<p class="toc1"><a href="#mapfl_group_objlists">3.0 Object lists files</a></p>
<p class="toc2"><a href="#mapfl_tng">3.1 Thing .TNG files</a></p>
<p class="toc2"><a href="#mapfl_apt">3.2 Action point .APT files</a></p>
<p class="toc2"><a href="#mapfl_lgt">3.3 Static light .LGT files</a></p>

<p class="toc1"><a href="#mapfl_group_levgraphics">4.0 Level graphics files</a></p>
<p class="toc2"><a href="#mapfl_cube">4.1 Making a world using cubes</a></p>
<p class="toc2"><a href="#mapfl_inf">4.2 Level style .INF files</a></p>
<p class="toc2"><a href="#mapfl_clm">4.3 Column .CLM files</a></p>
<p class="toc2"><a href="#mapfl_dat">4.4 Column position data .DAT files</a></p>
<p class="toc2"><a href="#mapfl_wib">4.5 Wibble .WIB files</a></p>
<p class="toc2"><a href="#mapfl_wlb">4.6 Water/Lava Block .WLB files</a></p>

<p class="toc1"><a href="#mapfl_group_scriptfiles">5.0 Script files</a></p>
<p class="toc2"><a href="#mapfl_txt">5.1 Level script .TXT files</a></p>
<p class="toc2"><a href="#mapfl_old">5.2 Script backup .OLD files</a></p>
<p class="toc2"><a href="#mapfl_adi">5.3 Adikted script .ADI files</a></p>

<p class="toc1"><a href="#mapfl_group_unusedfiles">6.0 Misellanous/unused files</a></p>
<p class="toc2"><a href="#mapfl_eff">6.1 Effects .EFF files</a></p>
<p class="toc2"><a href="#mapfl_doc">6.2 Description word .DOC files</a></p>
<p class="toc2"><a href="#mapfl_flg">6.3 Tile flags .FLG files</a></p>
<p class="toc2"><a href="#mapfl_ori">6.4 Room origin .ORI files</a></p>
<p class="toc2"><a href="#mapfl_vsn">6.5 Version .VSN files</a></p>
<p class="toc2"><a href="#mapfl_tmn">6.6 .TMN files</a></p>

<p class="toc1"><a href="#mapfl_credits">7.0 Credits</a></p>
<p class="toc1"><a href="#mapfl_changelog">8.0 Changes log</a></p>
<p class="toc1"><a href="#mapfl_refs">9.0 References</a></p>

<br clear="all"/>

<h1><a name="mapfl_group_introduction">1.0 Introduction to map files</a></h1>

<p class="std">Levels in Dungeon Keeper are written in multiple files.
Storing&nbsp;a map in more than one file makes it easier to modify the map,
but also may lead to problems when copying&nbsp;it, renaming or sharing
with other people. Knowlegde of what specific files do, and how they look
from inside is not crucial for mapmaker. Mapmaker&nbsp;only needs to know
file format of&nbsp;the level script (.TXT&nbsp;file), which is explained in
<a href="dk_scripting_ref.htm">Dungeon Keeper Script Commands Reference</a>.</p>

<br clear="all"/>

<h2><a name="mapfl_intro_overview">1.1 Overview of map files</a></h2>

<p class="std">Levels&nbsp;are stored in .\Levels\ directory on Dungeon Keeper&nbsp;CD.
If&nbsp;you want to modify them and use the modified ones, you will have to copy
all the levels to your Dungeon Keeper directory.
See&nbsp;<a href="dk_editor_hdinst.htm">Mapmakers Installation Instructions</a> for details.</p>


<p class="std">Level&nbsp;1 (the&nbsp;first level), consists of the following files:</p>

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

<p class="std">Not&nbsp;all of these files are required to play the map.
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

<p class="std">Rest&nbsp;of the files is not used by the game.
Note&nbsp;that if you're using ADiKtEd to modify the map files,
there may be another file in the list:</p>

<pre class="snip">map00001.adi</pre>

<p class="std">This&nbsp;file isn't used by the game, only by ADiKtEd.
If&nbsp;you're uploading level for end users, and the uploaded version
won't be edited anymore, then you may skip this file.</p>

<br clear="all"/>

<h2><a name="mapfl_rnc">1.2 RNC compression</a></h2>

<p class="std">Several of the Dungeon Keeper files are compressed with Rob Northern
Compression (RNC).  You can tell if a file is compressed, as the first three bytes
will be 'R' 'N' 'C'. The fourth byte is a 1 (as&nbsp;distinct from '1').</p>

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
<li class="std"><b>Compressed?:</b> Sometimes (22/58).</li>
<li class="std"><b>Description:</b> Determines type of "room" each tile is.</li>
<li class="std"><b>Format:</b> 85 lines of 85 tiles, each having a two byte entry.
Each entry only uses the first byte, the second byte being 0.</li>
<li class="std"><b>Notes:</b> None.</li>
</ul>

<p class="std">The&nbsp;.SLB file is basically main file of every map. It contains
information about map layout - says which subtile is places on which position.
The&nbsp;file consist of a two-byte entry for every map tile.</p>

<p class="std">Using .SLB file, the .CLM and .DAT files can be autogenerated.</p>

<p class="std">Slab values used in Dungeon Keeper are:</p>

<div class="embed">
<table style="margin-left: auto; margin-right: auto;">
<tr align=left><th>Number</th><th>Slab</th>
<th>Number</th><th>Slab</th>
</tr>
<tr>
<td>0</td><td>Rock</td>
<td>22</td><td>Torture room</td>
</tr>
<tr>
<td>1</td><td>Gold</td>
<td>24</td><td>Training room</td>
</tr>
<tr>
<td>2</td><td>Earth</td>
<td>26</td><td>Dungeon Heart pedestal</td>
</tr>
<tr>
<td>3</td><td>Earth with torch plate</td>
<td>28</td><td>Workshop</td>
</tr>
<tr>
<td>4</td><td>Wall</td>
<td>30</td><td>Scavenger room</td>
</tr>
<tr>
<td>5</td><td>Wall</td>
<td>32</td><td>Temple</td>
</tr>
<tr>
<td>6</td><td>Wall</td>
<td>34</td><td>Graveyard</td>
</tr>
<tr>
<td>7</td><td>Wall</td>
<td>36</td><td>Hatchery</td>
</tr>
<tr>
<td>8</td><td>Wall</td>
<td>38</td><td>Lair</td>
</tr>
<tr>
<td>9</td><td>Wall</td>
<td>40</td><td>Barracks</td>
</tr>
<tr>
<td>10</td><td>Unclaimed path</td>
<td>42/43</td><td>Wooden door</td>
</tr>
<tr>
<td>11</td><td>Claimed land</td>
<td>44/45</td><td>Braced door</td>
</tr>
<tr>
<td>12</td><td>Lava</td>
<td>46/47</td><td>Iron door</td>
</tr>
<tr>
<td>13</td><td>Water</td>
<td>48/49</td><td>Magic door</td>
</tr>
<tr>
<td>14</td><td>Portal</td>
<td>51</td><td>Bridge</td>
</tr>
<tr>
<td>16</td><td>Treasure room</td>
<td>52</td><td>Gem</td>
</tr>
<tr>
<td>18</td><td>Library</td>
<td>53</td><td>Guardpost</td>
</tr>
<tr><td>20</td><td>Prison</td></tr>
</table>
</div>

<br clear="all"/>

<h2><a name="mapfl_own">2.3 Ownership .OWN files</a></h2>

<ul>
<li class="std"><b>Size:</b> (85*3+1)*(85*3+1)=65536</li>
<li class="std"><b>Required?:</b> Yes.</li>
<li class="std"><b>Compressed?:</b> All but the first map.</li>
<li class="std"><b>Description:</b> Determine ownership of tiles.</li>
<li class="std"><b>Notes:</b> I can't see why this is in subtile format when
only one byte (or 3 bits, in fact) is needed per tile.</li>
</ul>

<p class="std">The&nbsp;file has one byte corresponding to every subtile
on the map. It also defines the border subtiles, which are invisible.
Border subtiles are: one at start and one at end of every column/row,
so they are indexed 0 and 255.</p>

<p class="std">Here&nbsp;is the list of proper values as C defines:</p>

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
 Every&nbsp;entry in such file has identical length.</p>

<p class="std">For objects which are placed on map, entries contain coordinates
 where the object is. Those coordinates are always stored in same form:</p>
<ul>
<li class="std"><b>For 2D coordinates:</b> 4 unsigned bytes: <b>sx tx sy ty</b><br/>
  The&nbsp;object is placed on a subtile <b>(tx,ty)</b> and its position within subtile is <b>(sx,sy)</b>.
  These&nbsp;are horizontal and vertical positions, counting from&nbsp;0.
  The&nbsp;values can be also interpreted as two 16-bit values (words). In&nbsp;that case,
  every word stores global position in the map coordinate system.</li>
<li class="std"><b>For 3D coordinates:</b> 6 unsigned bytes: <b>sx tx sy ty sz tz</b><br/>
  The object is placed on a cube <b>(tx,ty,tz)</b> and its position within cube is <b>(sx,sy,sz)</b>.
  The values can be also interpreted as three 16-bit values (words). It's&nbsp;same as
  with 2D coordinates, only there's Z coord which is height. So,&nbsp;<b>tz</b> is the number
  of cubes above ground level (note there is usually one cube above ground level,
  forming a floor). There&nbsp;are up to eight cubes in total per subtile.
  The&nbsp;<b>sz</b> gives the height within the cube.
</li>
</ul>

<br clear="all"/>

<h2><a name="mapfl_tng">3.1 Thing .TNG files</a></h2>

<ul>
<li class="std"><b>Size:</b> 2+(21*number of entries)</li>
<li class="std"><b>Required?:</b> Yes.</li>
<li class="std"><b>Compressed?:</b> Sometimes (18/58).</li>
<li class="std"><b>Description:</b> List of "things" in the dungeon.</li>
<li class="std"><b>Format:</b></li>
<li class="std">2 bytes: Number of 21 byte entries</li>
<li class="std">Each entry:</li>
<li class="std">0-5: Location</li>
<li class="std">6: Thing type</li>
<li class="std">7: Thing subtype (eg creature race, trap type)</li>
<li class="std">8: Owner</li>
<li class="std">9-20: Type specific data</li>
</ul>
<p class="std"><b>Notes:</b> A table of known values is below.</p>

<p class="std">Most of objects in Dungeon Keeper are things.
These&nbsp;are all objects which generate graphics effects with bitmap (2D) images.</p>

<p class="std">Things can have various "types". Each thing type has different features.
Here&nbsp;is a list of known types as C defines:</p>

<pre class="snip">#define THING_TYPE_NONE        0x00
#define THING_TYPE_ITEM        0x01
#define THING_TYPE_CREATURE    0x05
#define THING_TYPE_ROOMEFFECT  0x07
#define THING_TYPE_TRAP        0x08
#define THING_TYPE_DOOR        0x09</pre>

<p class="std">For&nbsp;every thing type, the meaning of some data is different:</p>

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
<li class="std"><b>Compressed?:</b> Never.
<li class="std"><b>Description:</b> Gives location of action points for
reference in <a href="#mapfl_txt">script (.txt)</a> files.</li>
<li class="std"><b>Format:</b><ul>
<li class="std">4 bytes: Number of 8 byte entries.</li>
<li class="std">Each entry:
<ul>
<li class="std">4 bytes: XY Location</li>
<li class="std">2 bytes: Range</li>
<li class="std">2 bytes: Action point number (points are usually in order, but
they don't have to be.</li>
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
<li class="std"><b>Compressed?:</b> Not usually (2/58).</li>
<li class="std"><b>Description:</b> Provides extra lighting.</li>
<li class="std"><b>Format:</b><ul>
<li class="std">4 bytes: Number of 20 byte entries.</li>
<li class="std">Each entry:<ul>
<li class="std">2 bytes: Range</li>
<li class="std">1 byte: Light intensivity</li>
<li class="std">7 bytes: unknown</li>
<li class="std">6 bytes: XYZ Location</li>
<li class="std">2 bytes: unknown.</li>
<li class="std">2 bytes: always -1 (0xffff).</li>
</ul></li></ul></li>
</ul>

<p class="std">The LGT file defines lights which, unlike torches, cannot
be destroyed. It should be put in centre of large rooms and on lava.</p>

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
<li class="std"><b>Compressed?:</b> Never.</li>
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
<li class="std"><b>Compressed?:</b> Sometimes (22/58).</li>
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
    <li class="std">5-6: Baseblock - determines the very lowest level
      (below the lowest cube). I&nbsp;think the block numbers here are
      different to the ones used by the cubes, but I'm not sure yet.
      This entry is mostly useful for water, lava, and hatcheries.</li>
    <li class="std">7: Orientation (always 0)</li>
    <li class="std">8-23: Cubes - there are 8 cubes, each having a 2 byte entry.
      The first cube usually forms the floor, etc, up to the ceiling.</li>
    </ul>
  </ul>
  <li class="std"><b>Notes:</b> .dat entries are pointers into this file.</li>
</ul>

<p class="std">Cube values:</p>

<div class="embed">
<table style="margin-left: auto; margin-right: auto;">
<tr align=left><th>Number (hex)</th><th>Description</th></tr>
<tr><td>1-3</td><td>Earth</td></tr>
<tr><td>4</td><td>Unknown</td></tr>
<tr><td>5</td><td>Earth</td></tr>
<tr><td>6-c</td><td>Unknown</td></tr>
<tr><td>d-f</td><td>Pillar for portal</td></tr>
<tr><td>10-17</td><td>Lair wall bits (main+corner)</td></tr>
<tr><td>18</td><td>Earth torch plate</td></tr>
<tr><td>19</td><td>Wall bottom section</td></tr>
<tr><td>1a</td><td>Path</td></tr>
<tr><td>1e-25</td><td>Lair border floor</td></tr>
<tr><td>26-2a</td><td>Unknown</td></tr>
<tr><td>2b</td><td>Rock</td></tr>
<tr><td>2c</td><td>Rock</td></tr>
<tr><td>2d</td><td>Rock</td></tr>
<tr><td>2e-30</td><td>Unknown</td></tr>
<tr><td>31</td><td>Gold</td></tr>
<tr><td>32</td><td>Gold</td></tr>
<tr><td>33</td><td>Gold</td></tr>
<tr><td>34-38</td><td>Unknown</td></tr>
<tr><td>39-3a</td><td>Treasure room pillar</td></tr>
<tr><td>3b-3d</td><td>Unknown</td></tr>
<tr><td>3e</td><td>Treasure room pillar</td></tr>
<tr><td>3f-40</td><td>Unknown</td></tr>
<tr><td>41</td><td>Treasure room pillar</td></tr>
<tr><td>42</td><td>Unknown</td></tr>
<tr><td>43-47</td><td>Wall centres (players 0-4)</td></tr>
<tr><td>48</td><td>Wall torch plate</td></tr>
<tr><td>49-4a</td><td>Dungeon heart pedestal pillar</td></tr>
<tr><td>4b-4c</td><td>Unknown</td></tr>
<tr><td>4d-4e</td><td>Top of blank wall</td></tr>
<tr><td>4f-50</td><td>Stone wall bits</td></tr>
<tr><td>51</td><td>Training wall main (bottom right)</td></tr>
<tr><td>52</td><td>Brick</td></tr>
<tr><td>53</td><td>Training wall main (bottom left)</td></tr>
<tr><td>54-5f</td><td>Woman wall (4 layers)</td></tr>
<tr><td>60-68</td><td>Twin wall (top 3 layers)</td></tr>
<tr><td>69-74</td><td>Shagging wall (4 layers)</td></tr>
<tr><td>75-76</td><td>Unknown</td></tr>
<tr><td>77</td><td>Torch plate</td></tr>
<tr><td>78-7f</td><td>Unknown</td></tr>
<tr><td>80</td><td>Claimed non-centre</td></tr>
<tr><td>81-88</td><td>Unknown</td></tr>
<tr><td>89-91</td><td>Round portal centre</td></tr>
<tr><td>95-98</td><td>Wall corner</td></tr>
<tr><td>99-9e</td><td>Treasure wall main</td></tr>
<tr><td>9f</td><td>Treasure room floor</td></tr>
<tr><td>a0-a2</td><td>Drapes (player 0)</td></tr>
<tr><td>a3</td><td>Unknown</td></tr>
<tr><td>a4</td><td>Dungeon heart pedestal edge</td></tr>
<tr><td>a5-a7</td><td>Unknown</td></tr>
<tr><td>a8-ad</td><td>Library wall main (2 layers)</td></tr>
<tr><td>ae</td><td>Library floor</td></tr>
<tr><td>af</td><td>Library floor (why two different?)</td></tr>
<tr><td>b0-b5</td><td>Library bookcase</td></tr>
<tr><td>b6-bb</td><td>Unknown</td></tr>
<tr><td>bc-bd</td><td>Prison wall corner centre</td></tr>
<tr><td>be-bf</td><td>Unknown</td></tr>
<tr><td>c0</td><td>Claimed player 0 centre</td></tr>
<tr><td>c1</td><td>Claimed player 1 centre</td></tr>
<tr><td>c2</td><td>Claimed player 2 centre</td></tr>
<tr><td>c3</td><td>Claimed player 3 centre</td></tr>
<tr><td>c7</td><td>Claimed player 4 centre</td></tr>
<tr><td>c8-d0</td><td>Prison floor/borders</td></tr>
<tr><td>d1-db</td><td>Unknown</td></tr>
<tr><td>dc</td><td>Dungeon heart pedestal centre</td></tr>
<tr><td>dd-e0</td><td>Unknown</td></tr>
<tr><td>e1-e6</td><td>Prison wall main (2 layers)</td></tr>
<tr><td>e8-f0</td><td>Torture wall main (2 layers)</td></tr>
<tr><td>f2-f7</td><td>Training wall main (top 2 layers)</td></tr>
<tr><td>f8</td><td>Unknown</td></tr>
<tr><td>f9-fa</td><td>Training wall pillar</td></tr>
<tr><td>fb</td><td>Training wall main (bottom middle)</td></tr>
<tr><td>fc</td><td>Training wall pillar</td></tr>
<tr><td>fd</td><td>Unknown</td></tr>
<tr><td>fe</td><td>Training border</td></tr>
<tr><td>ff-104</td><td>Workshop wall main (2 layers)</td></tr>
<tr><td>105-106</td><td>Unknown</td></tr>
<tr><td>107-109</td><td>Workshop non-centre</td></tr>
<tr><td>10a-10b</td><td>Unknown</td></tr>
<tr><td>10c-10e</td><td>Workshop wall corner centre</td></tr>
<tr><td>10f-114</td><td>Scavenger wall main (2 layers)</td></tr>
<tr><td>115</td><td>Unknown</td></tr>
<tr><td>116-118</td><td>Scavenger wall corner</td></tr>
<tr><td>119-11d</td><td>Unknown</td></tr>
<tr><td>11e</td><td>Temple wall corner</td></tr>
<tr><td>11f</td><td>Unknown</td></tr>
<tr><td>120</td><td>Temple wall corner</td></tr>
<tr><td>121</td><td>Dungeon heart part</td></tr>
<tr><td>122</td><td>Temple wall corner</td></tr>
<tr><td>123</td><td>Temple pool</td></tr>
<tr><td>124-125</td><td>Unknown</td></tr>
<tr><td>126-12e</td><td>Temple pool/magic door</td></tr>
<tr><td>12f-13a</td><td>Temple wall main</td></tr>
<tr><td>14b-14e</td><td>Library bookcase (ends)</td></tr>
<tr><td>14f-156</td><td>Hatchery wall main</td></tr>
<tr><td>157</td><td>Unknown</td></tr>
<tr><td>158</td><td>Hatchery wall corner centre</td></tr>
<tr><td>159</td><td>Hatchery pillar</td></tr>
<tr><td>15a</td><td>Hatchery border</td></tr>
<tr><td>15b</td><td>Hatchery wall corner centre</td></tr>
<tr><td>15c-162</td><td>Unknown</td></tr>
<tr><td>163-16b</td><td>Wooden door</td></tr>
<tr><td>16c-174</td><td>Braced door</td></tr>
<tr><td>175-17d</td><td>Iron door</td></tr>
<tr><td>17e-18d</td><td>Unknown</td></tr>
<tr><td>185-18d</td><td>Barracks main wall</td></tr>
<tr><td>18e-18f</td><td>Axe for barracks pillar</td></tr>
<tr><td>190</td><td>Centre of barracks corner column</td></tr>
<tr><td>191-1a8</td><td>Unknown</td></tr>
<tr><td>1a9</td><td>Centre of portal</td></tr>
<tr><td>1aa-1b1</td><td>Unknown</td></tr>
<tr><td>1b2</td><td>Graveyard wall right/left (middle layer)</td></tr>
<tr><td>1b3</td><td>Graveyard wall right/left (bottom layer)</td></tr>
<tr><td>1b4-1b8</td><td>Unknown</td></tr>
<tr><td>1b9</td><td>Gems</td></tr>
<tr><td>1ba</td><td>Gems</td></tr>
<tr><td>1bb</td><td>Gems</td></tr>
<tr><td>1bc</td><td>Gems</td></tr>
<tr><td>195-197</td><td>Twin wall (bottom layer of picture)</td></tr>
<tr><td>19a-1a5</td><td>Drapes (players 1-4)</td></tr>
</table>
</div>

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
<li class="std"><b>Compressed?:</b> Always.</li>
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
<li class="std"><b>Compressed?:</b> Always.</li>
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
<li class="std"><b>Compressed?:</b> Unknown.</li>
<li class="std"><b>Description:</b> Determines type of liquid each tile is.</li>
<li class="std"><b>Format:</b> 85 lines of 85 tiles, each having one byte entry.</li>
<li class="std"><b>Notes:</b> None.</li>
</ul>

<p class="std">Water and Lava Block files are used to mark where
on the map the water and lava is located. Normally, liquid blocks
are defined in SLB file. But&nbsp;if you will put a bridge over
the water or lava, the information about what it really was
is stored here.</p>

<br clear="all"/>

<h1><a name="mapfl_group_scriptfiles">5.0 Script files</a></h1>

<p class="std">.</p>

<br clear="all"/>

<h2><a name="mapfl_txt">5.1 Level script .TXT files</a></h2>

<ul>
<li class="std"><b>Size:</b> Varies.</li>
<li class="std"><b>Required?:</b> Yes.</li>
<li class="std"><b>Compressed?:</b> Never.</li>
<li class="std"><b>Description:</b> Level script which determines victory
conditions, enemy keepers actions, training mode, etc.</li>
<li class="std"><b>Format:</b> Text file.</li>
<li class="std"><b>Notes:</b> Description of the language can be found in
<a href="dk_scripting_ref.htm">Script&nbsp;Commands Reference</a>.</li>
</ul>

<p class="std">This is a pretty simple scripting language.
There&nbsp;are no loops or jumps, and condition testing is very basic.
There&nbsp;are only three statement forms - conditions, commands, and condition terminators.
Conditions are naturally nested, but that's about as complicated as it gets.</p>

<p class="std">Each line contains a single instruction. Whitespace in the form of
spaces and tabs is ignored. Comments begin with <b>REM</b>.
All unconditional commands (ie&nbsp;ones outside any condition statements) are executed
at the beginning of the game, then ignored.
All conditions are checked at regular intervals.</p>

<br clear="all"/>

<h2><a name="mapfl_old">5.2 Script backup .OLD files</a></h2>

<p class="std">This&nbsp;file contains just a previous version of the level script
(.TXT file). The&nbsp;.OLD files are created by some text editors as a backup.</p>

<br clear="all"/>

<h2><a name="mapfl_adi">5.3 Adikted script .ADI files</a></h2>

<p class="std">This is a text file which contains ADiKtEd script for
levels which were edited using ADiKtEd. The&nbsp;script stores commands
which are specific to ADiKtEd and cannot be used by the game or any other editor.
Using&nbsp;this file, ADiKtEd can support some special functions, which were
originally not supported by the game, such as Graffiti or Custom Columns.</p>

<br clear="all"/>

<h1><a name="mapfl_group_unusedfiles">6.0 Misellanous/unused files</a></h1>

<p class="std">Here you can find description of files which are unused because of
various reasons.</p>

<br clear="all"/>

<h2><a name="mapfl_eff">6.1 Effects .EFF files</a></h2>

<ul>
<li class="std"><b>Size:</b> 4804</li>
<li class="std"><b>Required?:</b> No. Present for 21/58 levels.</li>
<li class="std"><b>Compressed?:</b> Never.</li>
<li class="std"><b>Description:</b> Unknown effects.</li>
<li class="std"><b>Format:</b> Always the same - first 5 bytes are C8 00 00 00 04,
rest are zeros.</li>
<li class="std"><b>Notes:</b> None.</li>
</ul>

<p class="std">These&nbsp;were planned to be one of <a href="#mapfl_group_objlists">Object lists files</a>.
Unfortunately, they were never finished. The&nbsp;game never even tries to load the .EFF files.
They&nbsp;are completely unused.</p>

<br clear="all"/>

<h2><a name="mapfl_doc">6.2 Description word .DOC files</a></h2>

<p class="std">These&nbsp;files are Microsoft Word documents, which were made
as a text description of the map. Using&nbsp;a commercial program to
write map descriptions wasn't very good idea, so the descriptions were abandoned.</p>

<p class="std">Descriptions of the original maps in DOC files are inaccurate,
incomplete and sometimes they are only templates without any information.</p>

<p class="std">If you wish to create description of your map, you should use text files
(ie.&nbsp;call it .NFO), HTML documents (.HTM), or Rich Text Format (.RTF).
Using Ms&nbsp;Word format is not recommended.</p>

<br clear="all"/>

<h2><a name="mapfl_flg">6.3 Tile flags .FLG files</a></h2>

<ul>
<li><b>Size:</b> 131072</li>
<li><b>Required?:</b> Probably - doesn't exist for map 80.</li>
<li><b>Compressed?:</b> Always</li>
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

<h2><a name="mapfl_ori">6.4 Room origin .ORI files</a></h2>

<ul>
<li><b>Size:</b> 65536</li>
<li><b>Required?:</b> Probably not.</li>
<li><b>Compressed?:</b> Always.</li>
<li><b>Description:</b> Unknown.</li>
<li><b>Format:</b> Always just zeros.</li>
<li><b>Notes:</b> Obsolete file?</li>
</ul>

<p class="std">.</p>

<br clear="all"/>

<h2><a name="mapfl_vsn">6.5 Version .VSN files</a></h2>

<ul>
<li class="std"><b>Size:</b> 1</li>
<li class="std"><b>Required?:</b> No.</li>
<li class="std"><b>Compressed?:</b> Never.</li>
<li class="std"><b>Description:</b> Versioning system.</li>
<li class="std"><b>Format:</b> Single byte, 01 in every case.</li>
<li class="std"><b>Notes:</b> None.</li>
</ul>

<p class="std">These&nbsp;files were supposed to create versioning system.
The&nbsp;file contains one byte, which is always 01 in original maps.</p>

<p class="std">The&nbsp;game engine isn't loading these files, neither any
of the level editors.</p>

<br clear="all"/>

<h2><a name="mapfl_tmn">6.6 .TMN files</a></h2>

<ul>
<li class="std"><b>Size:</b> 1</li>
<li class="std"><b>Required?:</b> No.</li>
<li class="std"><b>Compressed?:</b> Never.</li>
<li class="std"><b>Description:</b> The function of these files is not known.</li>
<li class="std"><b>Format:</b> Always 1 byte, which is a 0.</li>
<li class="std"><b>Notes:</b> none.</li>
</ul>

<p class="std">These files, similar to INF, consists on only one byte.
But it is not certain if they always have size of 1 - maybe the first byte
defines number of entries.</p>

<br clear="all"/>

<h1><a name="mapfl_credits">7.0 Credits</a></h1>

<p class="std"><b>Documentation creator:</b> Tomasz Lis</p>

<p class="std"><b>Used information provided by:</b> Jon Skeet</p>

<br clear="all"/>

<h1><a name="mapfl_changelog">8.0 Changes log</a></h1>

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
