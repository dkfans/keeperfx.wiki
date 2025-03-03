# Wip Lua documentation
## introduction
currently lua is not complete, and not yet usable in keeperfx, wip code for it in this PR
https://github.com/dkfans/keeperfx/pull/2043
the documentation itself is also wip and bound to change

keeperfx uses luajit wich is based on the 5.1 of the lua language see the lua documentation, or any other 
this page will only go over the keeperfx specific implementation
https://www.lua.org/manual/5.1/

### setup ide
the recommended ide for writing is vscode together with this lua extention

https://marketplace.visualstudio.com/items?itemName=sumneko.lua
vscode extention, point workspace to correct folder, TODO say where
change from 5.4 to luajit TODO say where



## triggers
The logic in the scripts will be based on events that happen within the game,
all of the triggers can be found in fxdata/lua/triggers.lua
Here we'll show an example of 1 simple trigger, in this case when a unit gets slapped, something will happen as the location of the slap
```
function ThingToDoWhenSlapIsCast(eventData,triggerData)
  ThingToDoAtSlapPosition(eventData.stl_x,eventData.stl_y)
end

function OnGameStart()
  RegisterPowerCastEvent(ThingToDoWhenSlapIsCast, "POWER_SLAP")
end
```
the OnGameStart is a fixed function that will always trigger when the level starts, here you could call the initial setup of everything in the level, and create the base set of triggers, most of them will be created here, but if your logic requires it they can definitely be added inside of functions called by other triggers


```
---@param action function|string the function to call when the event happens
---@param powerKind? power_kind the spell type that triggers the event
---@return Trigger
function RegisterPowerCastEvent(action,powerKind)
    local trigData = {PowerKind = powerKind}
    local trigger = CreateTrigger("PowerCast",action,trigData)
    if powerKind then
        TriggerAddCondition(trigger, function(eventData,triggerData) return eventData.PowerKind == triggerData.PowerKind end)
    end
    return trigger
end
```

in the function you can see the event type that can trigger this event is "PowerCast", powerKind being optional and if not left out, it has an extra condition to only trigger when the triggers powerkind matches the one in of the event

you can then find the ProcessEvent to find all event related data available to the script
```
--- Called when a spell is cast on a unit
--- @param pwkind power_kind
--- @param caster Player
--- @param target_thing Creature
--- @param stl_x integer
--- @param stl_y integer
--- @param splevel integer
function OnPowerCast(pwkind, caster, target_thing, stl_x, stl_y, splevel)
    local eventData = {}
    eventData.Thing = target_thing
    eventData.PowerKind = pwkind
    eventData.Player = caster
    eventData.stl_x = stl_x
    eventData.stl_y = stl_y
    eventData.splevel = splevel
    ProcessEvent("PowerCast",eventData)
end
```
in the sample eventData.stl_x,eventData.stl_y are used

note, not all spells target specific units, in that case Thing would be nil
same with the subtile for spells like POWER_ARMAGEDDON and POWER_OBEY, those affect the entire level, thus making Thing, stl_x, stl_y all nil



## commands 
all native functions can be found in this file, 
https://github.com/PieterVdc/keeperfx/blob/lua/config/fxdata/lua/native.lua
the file makes the IDE aware of the functions DK provides, and doubles as documentation if you want to find something

the lua has support for most of the commands in the DKscript language, while also repeated in the native.lua file, the dkscript documentation could also be referenced for the overlapping ones, some commands might be changed, and some might only exist in 1 of the 2 or have an alternative way of doing so
[[New-and-Modified-Level-Script-Commands]]


the flow control is also different
`NEXT_COMMAND_REUSABLE` is not a thing in lua, all commands are always reusable in lua
you have to control flow in other ways, GameStart for example will generally only be run once, so all initialization code goes there

the special IF's in dkscript are also replaced with different syntax
you just compare variables which you can fetch like this
* PLAYER0.MONEY
* IF_ACTION_POINT todo
* IF_AVAILABLE `PLAYER0.AVAILABLE.WORKSHOP`
* IF_CONTROLS `PLAYER0.CONTROLS.IMP`
* IF_SLAB_OWNER and IF_SLAB_TYPE `slb = GET_SLAB(x,y)
slb.owner slb.type slb.style`
* IF_ALLIED PLAYER0.ALLIED_WITH(PLAYER2)


the commands related to flags are removed to assign to a flag simply assign
`PLAYER0.FLAG0 = 1`
calculations can also be done in lua, so no need for COMPUTE_FLAG either
`PLAYER0.CAMPAIGN_FLAG2 = PLAYER0.MONEY + 75 * PLAYER0.IMP`

the assignable variables, are regular flags 
eg. `PLAYER0.FLAG0 = 1`

campaign flags
eg. `PLAYER0.CAMPAIGN_FLAG2 = 1`´

sacrificed creatures
eg. `PLAYER0.SACRIFICED.IMP = 1`

and temple rewarded creatures
eg. `PLAYER0.REWARDED.IMP = 1`

attempting to assign to a variable that's not assignable will throw an error

commands that select a creature by criteria in DKScript now take a Creature directly, to still fetch them by criteria you can use getCreatureByCriterion

## savegames

all globals should be the global Game table, so it gets serialized




