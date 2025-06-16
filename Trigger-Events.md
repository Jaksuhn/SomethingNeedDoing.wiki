Both native macros and scripts can be run at any time, via the UI or via command, but they can also be set to run on certain [Trigger Events](https://github.com/Jaksuhn/SomethingNeedDoing/blob/05b8780130cb62835222318f7cef0ced04d4f8a0/SomethingNeedDoing/Core/Enums.cs#L57-L70). These come in two forms, macro-level trigger events and function-level trigger events. Macro-level trigger events are assigned in the metadata of a macro and mean the entire macro will be run when whatever selected event is triggered. Function-level trigger events are exclusive to non native macros and will trigger an individual function only while a script is running. They can be made by starting the name of the function with the name of the trigger event you'd like to subscribe to.

As a small example, the following script will print "loop counter: x" in chat where x is a number from 1-5. While it is doing that, if you happen to change territories it will print a notification in chat.
```lua
function loop()
    for i = 1, 5 do
        yield("/e loop counter: ".. i)
        yield("/wait " .. 1)
    end
end

function OnTerritoryChange() -- This will be automatically called only while the script is running!
    yield("/e changed territory!")
end

loop()
```

`OnAddonEvent` works similarly, but the name must also include the addon's name and event type you'd wish to subscribe to, such as:

```lua
function OnAddonEvent_SelectYesno_PostSetup
    -- your code here
end
```

The function name must *start with* the trigger event name but it does not have to only be that, so as to allow clear function names.

```lua
function OnTerritoryChange_CheckForDiadem
    -- your code here
end
```

When a trigger event occurs, you also get access to the `TriggerData` table, which has an `eventType` property, a `timestamp` property, and the kvps based on the args provided to the c# function.

```lua
function OnTerritoryChange()
    local changeTime = TriggerData.timestamp
    if TriggerData.territoryId then
        print("Territory changed to", TriggerData.territoryId, "at", changeTime)
    end
end
```