# Lua Documentation (WIP)

## Contents
- [Introduction](#introduction)
- [Setup IDE](#setup-ide)
- [Triggers](#triggers)
- [Commands](#commands)
  - [Flow Control](#flow-control)
  - [Conditional Checks](#conditional-checks)
  - [Flags and Variables](#flags-and-variables)
  - [Working with Creatures](#working-with-creatures)
- [Examples by Category](#examples-by-category)
- [Field Reference: Player Variables](#field-reference-player-variables)
- [Utility Functions](#utility-functions)
- [IDE Type Hinting](#ide-type-hinting)
- [Savegames](#savegames)

---

## Introduction
Lua support in KeeperFX is currently incomplete and not yet functional. The work-in-progress implementation is available in [this PR](https://github.com/dkfans/keeperfx/pull/2043). This documentation is also a work in progress and subject to change.

KeeperFX uses LuaJIT, which is based on Lua 5.1. For general Lua language reference, see the [official Lua 5.1 manual](https://www.lua.org/manual/5.1/). This document focuses specifically on KeeperFX's Lua implementation.

## Setup IDE
The recommended IDE for writing Lua scripts in KeeperFX is **VS Code** with the [sumneko Lua extension](https://marketplace.visualstudio.com/items?itemName=sumneko.lua).

**Note:**
- This is the second one when searching for "lua" in the VS Code extension marketplace.

### Steps to Set Up:
1. Install the Lua extension in VS Code.
2. Set the workspace folder and path. **(TODO: more detail)**
3. Change the Lua runtime to LuaJIT:
   - Open **VS Code Settings** (`Ctrl + ,`).
   - Search for "Lua › Runtime › Version."
   - Set it to **LuaJIT**.

## Triggers
Lua scripts in KeeperFX are event-driven, meaning they respond to in-game events (triggers). All available triggers are defined in `fxdata/lua/triggers.lua`.  
**(TODO: Replace with permalink once merged)**

### Example: Detecting a Creature Being Slapped
																										   

```lua
function ThingToDoWhenSlapIsCast(eventData, triggerData)
  ThingToDoAtSlapPosition(eventData.stl_x, eventData.stl_y)
end

function OnGameStart()
  RegisterPowerCastEvent(ThingToDoWhenSlapIsCast, "POWER_SLAP")
end
```

- `OnGameStart` is a fixed function that runs at level start. It is commonly used to set up triggers.
- `RegisterPowerCastEvent` binds an event listener for when a spell is cast.

### Registering an Event Listener
																	 

```lua
---@param action function|string Function to call when the event occurs
---@param powerKind? power_kind Optional: Specific spell type that triggers the event
---@return Trigger
function RegisterPowerCastEvent(action, powerKind)
  local trigData = {PowerKind = powerKind}
  local trigger = CreateTrigger("PowerCast", action, trigData)
  if powerKind then
    TriggerAddCondition(trigger, function(eventData, triggerData)
      return eventData.PowerKind == triggerData.PowerKind
    end)
  end
  return trigger
end
```

																			   
									

																						  


```lua
--- Called when a spell is cast on a unit
--- @param pwkind power_kind
--- @param caster Player
--- @param target_thing Creature
--- @param stl_x integer
--- @param stl_y integer
--- @param splevel integer
function OnPowerCast(pwkind, caster, target_thing, stl_x, stl_y, splevel)
  local eventData = {
    Thing = target_thing,
    PowerKind = pwkind,
    Player = caster,
    stl_x = stl_x,
    stl_y = stl_y,
    splevel = splevel
  }
  ProcessEvent("PowerCast", eventData)
end
```

		 
> 💡 Not all spells target a unit or a position. Some fields may be `nil`.


## Commands
All native functions can be found in [`native.lua`](https://github.com/PieterVdc/keeperfx/blob/lua/config/fxdata/lua/native.lua)  
**(TODO: Replace with permalink once merged)**

																																
														

This file serves two purposes:
- It informs the IDE about the native functions provided by DK.
- It acts as a reference for available Lua functions.

KeeperFX Lua supports most commands from the original DKScript language. While many are duplicated in `native.lua`, the [DKScript documentation](https://keeperfx.net/wiki/Level-Script-Commands) is also useful. Be aware:
- Some commands behave differently or have new syntax.
- Some are unique to either DKScript or Lua.
- There are alternative approaches for some DKScript-only features.

### Flow Control

														   

- `NEXT_COMMAND_REUSABLE` is not needed — all Lua commands are reusable.
- Use standard Lua flow control (`if`, `while`, `for`, etc.).
- Use `OnGameStart()` for initialization logic.

### Conditional Checks

																						 

- **Player variables**:  
  `PLAYER0.MONEY`

- **Action Point trigger**:  
  ```lua
  RegisterOnActionPointEvent(function()
      Add_party_to_level(PLAYER_GOOD, "PARTY2", 1, 1)
  end, 2, PLAYER0)
  ```

- **Checks**:
  ```lua
  PLAYER0:AVAILABLE("WORKSHOP")
  PLAYER0:CONTROLS("IMP")
  ```

- **Slab properties**:
  ```lua
  local slab = GET_SLAB(x, y)
  slab.owner
  slab.type
  slab.style
  ```

- **Allied check**:
  ```lua
  PLAYER0:ALLIED_WITH(PLAYER2)
  ```

### Flags and Variables

																									  

- **Regular flags**:
  ```lua
  PLAYER0.FLAG0 = 1
  ```

- **Campaign flags**:
  ```lua
  PLAYER0.CAMPAIGN_FLAG2 = 1
  ```

- **Sacrificed creatures**:
  ```lua
  PLAYER0.SACRIFICED.IMP = 1
  ```

- **Temple-rewarded creatures**:
  ```lua
  PLAYER0.REWARDED.IMP = 1
  ```

- **Math operations**:
  ```lua
  PLAYER0.CAMPAIGN_FLAG2 = PLAYER0.MONEY + 75 * PLAYER0.IMP
  ```

> ⚠️ Assigning to an invalid or read-only variable will throw an error.

							
> 💡 **Note on naming**: Avoid using generic flags like `PLAYER0.FLAG0` unless necessary. Prefer descriptive names:
						  
		
							  
	 
		 
> ```lua
> Game.roundCounter = roundCounter
> ```

### Working with Creatures
- To select a creature by criteria:
  ```lua
  local imp = Get_creature_by_criterion(PLAYER0, "IMP", "MOST_EXPERIENCED")
  ```

- To interact with them:
  ```lua
  imp:Creature_walk_to(50, 50)
  imp:levelUp(2)
  imp:Kill_creature()
  ```

	  
						   
   
## Examples by Category

### 🎮 Game Setup

```lua
															  
Set_generate_speed(300)

									  
Start_money(PLAYER0, 7500)

																 
Creature_available(PLAYER1, "TROLL", true, 2)
```

### 🤖 Spawning Creatures & Parties

```lua
--when spawning a creature you could store it in a variable, this var can then later be used to do things with said unit
local dragon = Add_creature_to_level(PLAYER0, "DRAGON", 1, 3, 200)

														 
Create_party("RAIDERS")
Add_to_party("RAIDERS", "TUNNELLER", 5, 0, "ATTACK_DUNGEON_HEART", 0)
Add_tunneller_party_to_level(PLAYER0, "RAIDERS", 2, "DUNGEON", 1, 5, 0)
```

### 🧠 Scripting Logic

```lua
--when one of PLAYER0's units enters actionpoint 3, show message 42
RegisterOnActionPointEvent(function() Display_information(42, PLAYER0) end, 3, PLAYER0)


```

## Field Reference: Player Variables
| Field Name               | Description                                             |
|--------------------------|---------------------------------------------------------|
| `PLAYER0.MONEY`          | Amount of gold the player currently has                |
| `PLAYER0.IMP`            | Number of imps controlled                              |
| `PLAYER0.FLAG0`          | General-purpose flag (avoid if not needed)            |
| `PLAYER0.CAMPAIGN_FLAG2` | A campaign-wide persistent flag                        |

these are the same as Dkscript, so find full list [in dkscript document](https://github.com/dkfans/keeperfx/wiki/Level-Script-commands#variables)

> 💡 Use `Game.someDescriptiveName` for custom flags instead of `FLAG0` where possible.

																						 

																			   
																			   
																			   
																			   
											   
																			 

																																						   

   

## Utility Functions

												

```lua
-- Get a creature by criteria
local imp = Get_creature_by_criterion(PLAYER0, "IMP", "MOST_EXPERIENCED")

-- Reveal map area
Reveal_map_location(PLAYER0, 1, 9)

-- Check action point
if Is_actionpoint_activated_by_player(PLAYER0, 3) then
  -- do something...
end
```

   

## IDE Type Hinting
Thanks to annotations in `native.lua`, the Lua language server supports:
																		
- Autocompletion
- Hover documentation
- Type checking

This improves the experience in VS Code significantly.
   

## Savegames
All persistent data should be stored in the global `Game` table:
```lua
Game.hasTriggeredEvent = true
Game.playerScore = 1234
```