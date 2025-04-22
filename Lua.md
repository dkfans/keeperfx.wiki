# Lua Documentation (WIP)

## Introduction
Lua support in KeeperFX is currently incomplete and not yet functional. The work-in-progress implementation is available in [this PR](https://github.com/dkfans/keeperfx/pull/2043). This documentation is also a work in progress and subject to change.

KeeperFX uses LuaJIT, which is based on Lua 5.1. For general Lua language reference, see the [official Lua 5.1 manual](https://www.lua.org/manual/5.1/). This document focuses specifically on KeeperFX's Lua implementation.

## Setup IDE
The recommended IDE for writing Lua scripts in KeeperFX is **VS Code** with the [sumneko Lua extension](https://marketplace.visualstudio.com/items?itemName=sumneko.lua).

**Note:**
- This is the second one when searching for lua extension in vscode, the first one isn't as comprehensive as the sumneko one

### Steps to Set Up:
1. Install the Lua extension in VS Code.
2. Set the workspace folder and path. **(TODO: more detail)**
3. Change the Lua runtime to LuaJIT:
   - Open **VS Code Settings** (`Ctrl + ,`).
   - Search for "Lua › Runtime › Version."
   - Set it to **LuaJIT**.

## Triggers
Lua scripts in KeeperFX are event-driven, meaning they respond to in-game events (triggers). All available triggers are defined in `fxdata/lua/triggers.lua`**(TODO: Make link to final file in github)**.

### Example: Detecting a Creature Being Slapped
The following example listens for when a creature is slapped and executes an action at the slap's location:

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
The function below registers an event trigger for a spell being cast:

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

- If `powerKind` is specified, the event will only trigger for that spell type.
- The event type is **"PowerCast"**.

the `OnPowerCast` has more details on all the data that is accessible related to the event


```lua
--- Called when a spell is cast on a unit
--- @param pwkind power_kind Spell type
--- @param caster Player Caster of the spell
--- @param target_thing Creature Target creature (if applicable)
--- @param stl_x integer X-coordinate (if applicable)
--- @param stl_y integer Y-coordinate (if applicable)
--- @param splevel integer Spell level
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

**Note:**
- Not all spells target specific units or locations, those values would then just be `nil`


## Commands

All native functions can be found in [native.lua](https://github.com/PieterVdc/keeperfx/blob/lua/config/fxdata/lua/native.lua)  
**(TODO: Update link to point to final file on GitHub)**

This file serves two purposes:
- It informs the IDE about the native functions provided by DK.
- It acts as a reference for available Lua functions.

Lua supports most of the commands from the original DKScript language. While many are duplicated in `native.lua`, you can also consult the [[DKScript command documentation](https://keeperfx.net/wiki/Level-Script-Commands)](https://keeperfx.net/wiki/Level-Script-Commands) for reference. Keep in mind:
- Some commands have different syntax or behavior.
- Some commands are unique to either DKScript or Lua.
- Alternatives may exist for DKScript-only features.

### Flow Control

Flow control works differently in Lua compared to DKScript:

- `NEXT_COMMAND_REUSABLE` is not needed — all Lua commands are reusable.
- Use standard Lua logic and structure for flow control.
- Initialization code typically goes in `GameStart`, which runs once at the beginning.

### Conditional Checks

Special `IF` statements in DKScript are replaced with standard Lua expressions. Examples:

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

Flag-related commands from DKScript have been removed. You can directly assign values to flags in Lua:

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

> 💡 **Note on naming**:  
> While fields like `PLAYER0.FLAG0` are supported (and sometimes necessary when mixing Lua with DKScript), they are not recommended for standalone Lua scripting. Use more descriptive names to make your code easier to read and maintain.  
> For example, instead of:
> ```lua
> PLAYER0.FLAG0 = roundCounter
> ```
> Prefer:
> ```lua
> Game.roundCounter = roundCounter
> ```

### Creature Selection

In Lua, commands that operate on creatures now take a `Creature` object directly.  
To select creatures by criteria (as DKScript allows), use:

```lua
getCreatureByCriterion(...)
```
## 🧪 Examples by Category

### 🎮 Game Setup

```lua
-- Set how often new creatures are generated (every 300 turns)
Set_generate_speed(300)

-- Give PLAYER0 7500 gold at the start
Start_money(PLAYER0, 7500)

-- Allow PLAYER1 to attract Trolls even without the required room
Creature_available(PLAYER1, "TROLL", true, 2)
```

### 🤖 Spawning Creatures & Parties

```lua
-- Add a level 3 Dragon carrying 200 gold to an action point
Add_creature_to_level(PLAYER0, "DRAGON", 1, 3, 200)

-- Add a party with a tunneler that digs toward the enemy
Create_party("RAIDERS")
Add_to_party("RAIDERS", "TUNNELLER", 5, 0, "ATTACK_DUNGEON_HEART", 0)
Add_tunneller_party_to_level(PLAYER0, "RAIDERS", 2, "DUNGEON", 1, 5, 0)
```

### 🧠 Scripting Logic

```lua
-- Run something when an action point is triggered
RegisterOnActionPointEvent(function()
    Display_information(42, PLAYER0)
end, 3, PLAYER0)

-- Conditional logic using timers and flags
if PLAYER0.TIMER0 > 600 and not Game.eventTriggered then
    Game.eventTriggered = true
    Win_game(PLAYER0)
end
```

---

## 📖 Field Reference: Player Variables

Based on the `Player` class in `native.lua`, you can add a **reference table** like this:

| Field Name             | Description                                        |
|------------------------|----------------------------------------------------|
| `PLAYER0.MONEY`        | Amount of gold the player currently has            |
| `PLAYER0.IMP`          | Number of imps controlled                          |
| `PLAYER0.FLAG0`        | A general-purpose flag (use `Game.someFlag` instead if possible) |
| `PLAYER0.CAMPAIGN_FLAG2` | A campaign-wide persistent flag                |

> 💡 **Tip**: Prefer using `Game.someDescriptiveName` for custom flags and state instead of `PLAYER0.FLAG0`, unless you need compatibility with DKScript.

---

## 🧰 Utility Functions

Highlight handy ones users might not know about:

```lua
-- Get a creature by criteria (e.g. most experienced imp)
local imp = Get_creature_by_criterion(PLAYER0, "IMP", "MOST_EXPERIENCED")

-- Reveal a map area to the player
Reveal_map_location(PLAYER0, 1, 9)

-- Check if an action point was activated
if Is_actionpoint_activated_by_player(PLAYER0, 3) then
    -- do something...
end
```

---

## ✨ IDE Type Hinting

Since `native.lua` includes detailed annotations, remind users they get:
- Autocompletion
- Type inference
- Hover tooltips in VS Code (with Lua language server)


---

## Savegames

All global variables should be stored inside the global `Game` table to ensure they are serialized correctly with the savegame system.
