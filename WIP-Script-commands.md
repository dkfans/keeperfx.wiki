# Table of Contents
* [Miscellaneous Commands](<#Miscellaneous Commands>)
  * [LEVEL_VERSION](#LEVEL_VERSION)
  * [REM](https://lubiki.keeperklan.com/dk1_docs/dk_scripting_ref.htm#scrpt_cmd_rem)
  * [WIN_GAME](https://lubiki.keeperklan.com/dk1_docs/dk_scripting_ref.htm#scrpt_cmd_win_game)
  * [LOSE_GAME](https://lubiki.keeperklan.com/dk1_docs/dk_scripting_ref.htm#scrpt_cmd_lose_game)
 
* Setup Commands
  * [SET_GENERATE_SPEED](https://lubiki.keeperklan.com/dk1_docs/dk_scripting_ref.htm#scrpt_cmd_set_generate_speed)
  * [COMPUTER_PLAYER](https://lubiki.keeperklan.com/dk1_docs/dk_scripting_ref.htm#scrpt_cmd_computer_player)
  * [START_MONEY](https://lubiki.keeperklan.com/dk1_docs/dk_scripting_ref.htm#scrpt_cmd_start_money)
  * [MAX_CREATURES](https://lubiki.keeperklan.com/dk1_docs/dk_scripting_ref.htm#scrpt_cmd_max_creatures)
  * [ALLY_PLAYERS](#ALLY_PLAYERS)
  * [DEAD_CREATURES_RETURN_TO_POOL](https://lubiki.keeperklan.com/dk1_docs/dk_scripting_ref.htm#scrpt_cmd_dead_creatures_return_to_pool)
  * [CREATURE_AVAILABLE](#CREATURE_AVAILABLE)

* Manipulating Configs
  * [SET_DOOR_CONFIGURATION](#SET_DOOR_CONFIGURATION)
  * [SET_OBJECT_CONFIGURATION](#SET_OBJECT_CONFIGURATION)
  * [SET_TRAP_CONFIGURATION](#SET_TRAP_CONFIGURATION)
  * [SET_CREATURE_CONFIGURATION](#SET_CREATURE_CONFIGURATION)
  * [SET_DOOR_CONFIGURATION](#SET_DOOR_CONFIGURATION)
  * [SET_TRAP_CONFIGURATION](#SET_TRAP_CONFIGURATION)
  * [SET_GAME_RULE](#SET_GAME_RULE)

* Creatures, Spells, Traps and Doors
  * 5.1 ADD_CREATURE_TO_POOL(​[creature],​[a])
  * ROOM_AVAILABLE
  * 5.4 MAGIC_AVAILABLE(​[player],​[spell],​[can be available],​[is available])
  * 5.5 DOOR_AVAILABLE(​[player],​[door],​[can be available],​[number available])
  * 5.6 TRAP_AVAILABLE(​[player],​[trap],​[can be available],​[number available])

* Manipulating Research
  * 7.1 RESEARCH(​[player],​[research type],​[room or spell],​[a])
  * 7.1.1 DEFAULT RESEARCH VALUES
  * 7.2 [RESEARCH_ORDER](#RESEARCH_ORDER)

* Adding New Creatures and Parties to the Level
  * 8.1 ADD_CREATURE_TO_LEVEL(​[player],​[creature],​[action point],​[a],​[experience],​[gold])
  * 8.2 ADD_TUNNELLER_TO_LEVEL(​[player],​[action point],​[head for],​[action point/target player],​[experience],​[gold])
  * 8.3 CREATE_PARTY(​[party name])
  * 8.4 ADD_TO_PARTY(​[party name],​[creature],​[experience],​[gold],​[objective],​[countdown])
  * 8.5 [DELETE_FROM_PARTY](#DELETE_FROM_PARTY)
  * 8.6 ADD_PARTY_TO_LEVEL(​[player],​[name],​[action point],​[a])
  * 8.7 ADD_TUNNELLER_PARTY_TO_LEVEL(​[player],​[party name],​[action point],​[head for],​[action point/target player],​[experience],​[gold])

* Displaying information and affecting interface
  * 9.2 DISPLAY_OBJECTIVE_WITH_POS(​[a],​[x],​[y])
  * 9.4 DISPLAY_INFORMATION_WITH_POS(​[a],​[x],​[y])
  * 9.7 TUTORIAL_FLASH_BUTTON(​[button],​[player])
  * 9.8 BONUS_LEVEL_TIME(​[a])
  * [DISPLAY_COUNTDOWN](#DISPLAY_COUNTDOWN)
  * [DISPLAY_INFORMATION](#DISPLAY_INFORMATION)
  * [DISPLAY_OBJECTIVE](#DISPLAY_OBJECTIVE)
  * SET_TIMER(​[player],​[timer])
  * [DISPLAY_TIMER](#DISPLAY_TIMER)
  * [DISPLAY_VARIABLE](#DISPLAY_VARIABLE)
  * [HIDE_TIMER](#HIDE_TIMER)
  * [ADD_TO_TIMER](#ADD_TO_TIMER)
  * [HIDE_VARIABLE](#HIDE_VARIABLE)
  * [PLAY_MESSAGE](#PLAY_MESSAGE)
  * [QUICK_INFORMATION](#QUICK_INFORMATION)
  * [QUICK_OBJECTIVE](#QUICK_OBJECTIVE)
  * QUICK_INFORMATION_WITH_POS, QUICK_OBJECTIVE_WITH_POS
  * [QUICK_MESSAGE](#QUICK_MESSAGE)
  * [DISPLAY_MESSAGE](#DISPLAY_MESSAGE)

* script flow control
  * 3.7 IF_ACTION_POINT(​[action point],​[player])
  * 3.9 ENDIF
  * [IF_AVAILABLE](#IF_AVAILABLE)
  * [IF_CONTROLS](#IF_CONTROLS)
  * [IF_SLAB_OWNER](#IF_SLAB_OWNER)
  * [IF_SLAB_TYPE](#IF_SLAB_TYPE)
  * [IF](#IF)
  * 3.10 RESET_ACTION_POINT(​[action point])
  * 3.11 NEXT_COMMAND_REUSABLE
  * [RUN_AFTER_VICTORY](#RUN_AFTER_VICTORY)

* Manipulating Map
  * [REVEAL_MAP_LOCATION](#REVEAL_MAP_LOCATION)
  * [REVEAL_MAP_RECT](#REVEAL_MAP_RECT)
  * [CHANGE_SLAB_OWNER](#CHANGE_SLAB_OWNER)
  * [CHANGE_SLAB_TYPE](#CHANGE_SLAB_TYPE)
  * [CONCEAL_MAP_RECT](#CONCEAL_MAP_RECT)
  * [REVEAL_MAP_LOCATION](#REVEAL_MAP_LOCATION)

* Manipulating Creature stats
  * 6.1 SET_CREATURE_MAX_LEVEL(​[player],​[creature],​[max experience])
  * 6.2 SET_CREATURE_STRENGTH(​[creature],​[a])
  * 6.3 SET_CREATURE_HEALTH(​[creature],​[a])
  * 6.4 SET_CREATURE_ARMOUR(​[creature],​[a])
  * 6.5 SET_CREATURE_FEAR(​[creature],​[a])
  * [SET_CREATURE_FEAR_STRONGER](#SET_CREATURE_FEAR_STRONGER)
  * [SET_CREATURE_FEAR_WOUNDED](#SET_CREATURE_FEAR_WOUNDED)
  * [SET_CREATURE_FEARSOME_FACTOR](#SET_CREATURE_FEARSOME_FACTOR)
  * [SET_CREATURE_PROPERTY](#SET_CREATURE_PROPERTY)
  * [SET_CREATURE_TENDENCIES](#SET_CREATURE_TENDENCIES)
  * [CREATURE_ENTRANCE_LEVEL](#CREATURE_ENTRANCE_LEVEL)


* Manipulating individual Creatures
  * [TRANSFER_CREATURE](#TRANSFER_CREATURE)
  * [KILL_CREATURE](#KILL_CREATURE)
  * [LEVEL_UP_CREATURE](#LEVEL_UP_CREATURE)
  * [CHANGE_CREATURE_OWNER](#CHANGE_CREATURE_OWNER)
  * [CHANGE_CREATURES_ANNOYANCE](#CHANGE_CREATURES_ANNOYANCE)
  * [CHANGE_CREATURES_ANNOYANCE](#CHANGE_CREATURES_ANNOYANCE)
  * [CHANGE_CREATURES_ANNOYANCE](#CHANGE_CREATURES_ANNOYANCE)
  * [CHANGE_CREATURES_ANNOYANCE](#CHANGE_CREATURES_ANNOYANCE)
  * [CHANGE_CREATURES_ANNOYANCE](#CHANGE_CREATURES_ANNOYANCE)

* Manipulating Flags
  * [ADD_TO_FLAG](#ADD_TO_FLAG)
  * [COMPUTE_FLAG](#COMPUTE_FLAG)
  * [SET_FLAG](#SET_FLAG)
  * [RANDOMISE_FLAG](#RANDOMISE_FLAG)
  * [EXPORT_VARIABLE](#EXPORT_VARIABLE)

* Tweaking computer players
  * 10.1 COMPUTER PLAYER CONTROL PARAMETERS
  * 10.2 SET_COMPUTER_PROCESS(​[player],​["process name"],​[priority],​[data1],​[data2],​[data3],​[data4])
  * 10.3 SET_COMPUTER_CHECKS(​[player],​["checks name"],​[check every],​[data1],​[data2],​[data3],​[data4])
  * 10.4 SET_COMPUTER_EVENT(​[player],​["event name"],​[data1],​[data2])
  * 10.5 SET_COMPUTER_GLOBALS(​[player],​[a],​[a],​[a],​[a],​[a],​[a])
  * [SET_COMPUTER_EVENT](#SET_COMPUTER_EVENT)
  * [COMPUTER_DIG_TO_LOCATION](#COMPUTER_DIG_TO_LOCATION)

* specials
  * [USE_SPECIAL_INCREASE_LEVEL](#USE_SPECIAL_INCREASE_LEVEL)
  * [USE_SPECIAL_MULTIPLY_CREATURES](#USE_SPECIAL_MULTIPLY_CREATURES)
  * [USE_SPECIAL_MAKE_SAFE](#USE_SPECIAL_MAKE_SAFE)
  * [USE_SPECIAL_LOCATE_HIDDEN_WORLD](#USE_SPECIAL_LOCATE_HIDDEN_WORLD)
  * [USE_SPECIAL_TRANSFER_CREATURE](#USE_SPECIAL_TRANSFER_CREATURE)

* other
  * [CREATE_EFFECT](#CREATE_EFFECT)
  * [CREATE_EFFECT_AT_POS](#CREATE_EFFECT_AT_POS)
  * [CREATE_EFFECTS_LINE](#CREATE_EFFECTS_LINE)
  * [HEART_LOST_OBJECTIVE](#HEART_LOST_OBJECTIVE)
  * [HEART_LOST_QUICK_OBJECTIVE](#HEART_LOST_QUICK_OBJECTIVE)
  * [REMOVE_SACRIFICE_RECIPE](#REMOVE_SACRIFICE_RECIPE)
  * [SET_SACRIFICE_RECIPE](#SET_SACRIFICE_RECIPE)
  * [SET_HEART_HEALTH](#SET_HEART_HEALTH)
  * [SET_BOX_TOOLTIP](#SET_BOX_TOOLTIP)
  * [SET_BOX_TOOLTIP_ID](#SET_BOX_TOOLTIP_ID)
  * [SET_CREATURE_INSTANCE](#SET_CREATURE_INSTANCE)
  * [SET_DOOR](#SET_DOOR)
  * [USE_POWER](#USE_POWER)
  * [USE_POWER_AT_LOCATION](#USE_POWER_AT_LOCATION)
  * [USE_POWER_AT_POS](#USE_POWER_AT_POS)
  * [USE_POWER_ON_CREATURE](#USE_POWER_ON_CREATURE)
  * [ADD_BONUS_TIME](#ADD_BONUS_TIME)
  * [BONUS_LEVEL_TIME](#BONUS_LEVEL_TIME)
  * [ADD_HEART_HEALTH](#ADD_HEART_HEALTH)
  * [ADD_OBJECT_TO_LEVEL](#ADD_OBJECT_TO_LEVEL)
  * [USE_SPELL_ON_CREATURE](#USE_SPELL_ON_CREATURE)
  * [ADD_GOLD_TO_PLAYER](#ADD_GOLD_TO_PLAYER)
  * [BONUS_LEVEL_TIME](#BONUS_LEVEL_TIME)

* Parameters
  * [Variables](#Variables)
  * [Location](#Location)
  * [Players](#Players)
  * Player name
  * [Creature](#Creature)
  * [Criterion](#Criterion)
  * 2.1 GAME TURNS
  * 2.4 COMPARISONS
  * 2.5 ACTION POINTS
  * 2.6 CREATURE NAMES
  * 2.7 ROOM NAMES
  * 2.8 DOOR AND TRAP NAMES
  * 2.9 SPELL NAMES

* functions
  *  [DRAWFROM](#DRAWFROM)
  *  [RANDOM](#RANDOM)
  *  [IMPORT](#IMPORT)

* depricated
  *  [ADD_TO_CAMPAIGN_FLAG](#ADD_TO_CAMPAIGN_FLAG)
  *  [SET_CAMPAIGN_FLAG](#SET_CAMPAIGN_FLAG)

* unknown
  * 9.9 SET_MUSIC(​[a])
  * SET_HATE([a],[a],[a]) NNN
  * SWAP_CREATURE([?],[?]) AA
***


duplicates
  *  ADD_TO_CAMPAIGN_FLAG
  *  SET_CAMPAIGN_FLAG
  * 5.2 CREATURE_AVAILABLE(​[player],​[creature],​[can be available],​[is available])
  * 3.6 IF(​[player],​[variable][comparison][a])
  * IF
  * 3.8 IF_AVAILABLE(​[player],​[name]​[comparison]​[a])
  * 5.3 ROOM_AVAILABLE(​[player],​[room],​[can be available],​[is available])
  * ADD_TO_FLAG
  * 3.4 SET_FLAG(​[player],​[flag],​[a])
  * [ALLY_PLAYERS](https://lubiki.keeperklan.com/dk1_docs/dk_scripting_ref.htm#scrpt_cmd_ally_players)
  * CHANGE_SLAB_OWNER
  * CHANGE_SLAB_TYPE
  * 9.5 QUICK_OBJECTIVE(​[a],​["objective"],​[where])
  * 9.6 QUICK_INFORMATION(​[a],​["information"])
  * 9.1 DISPLAY_OBJECTIVE(​[a],​[player])
  * 9.3 DISPLAY_INFORMATION(​[a])
  * 2.2 PLAYERS
  * 2.3 VARIABLES
