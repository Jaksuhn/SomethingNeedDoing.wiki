# Trigger Events

Both native macros and Lua scripts can be run at any time via the UI or commands, but they can also be set to run automatically on certain **Trigger Events**. These come in two forms:

## Macro-Level Trigger Events

Macro-level trigger events are assigned in the metadata of a macro and cause the **entire macro** to be executed when the selected event occurs.

### Available Trigger Events

See the auto-generated docs inside the plugin

## Function-Level Trigger Events

Function-level trigger events are exclusive to Lua scripts and will trigger an **individual function** while the script is running. They are created by naming functions with the trigger event name as a prefix.

### Function Naming Convention

Functions must start with the trigger event name (case-insensitive):

```lua
function OnTerritoryChange()
    -- This function will be called when territory changes
    print("Territory changed!")
end

function OnCombatStart()
    -- This function will be called when combat starts
    print("Combat started!")
end
```

### OnAddonEvent Function Naming

For addon events, the function name must follow this pattern:

```
OnAddonEvent_AddonName_EventType
```

Example:

```lua
function OnAddonEvent_SelectYesno_PostSetup()
    -- This function will be called when the SelectYesno addon's PostSetup event fires
    print("Yes/No dialog appeared!")
end
```

### Function Name Flexibility

The function name must _start with_ the trigger event name but doesn't have to be exactly that, allowing for descriptive function names:

```lua
function OnTerritoryChange_CheckForDiadem()
    -- This function will still be triggered by OnTerritoryChange
    if TriggerData.territoryType == 901 then
        print("Entered Diadem!")
    end
end
```

## TriggerData Access

When a trigger event occurs, you get access to the `TriggerData` table, which contains:

- **eventType** - The type of trigger event that fired
- **timestamp** - When the event occurred
- **Additional properties** - Varies by event type

### Event-Specific Data

Different trigger events provide different data in `TriggerData`:

```lua
function OnTerritoryChange()
    local changeTime = TriggerData.timestamp
    local territoryId = TriggerData.territoryType
    print("Territory changed to", territoryId, "at", changeTime)
end

function OnChatMessage()
    local messageType = TriggerData.type
    local sender = TriggerData.sender
    local message = TriggerData.message
    print("Chat:", messageType, "from", sender, ":", message)
end
```

## Important Limitations

### ⚠️ No Yielding in Function-Level Triggers

Function-level trigger functions **cannot use `yield()`**. As a workaround, you can use the `Engines` module to call another engine, in this case the native, but doing so executes the command immediately, meaning `waits` are not possible. This is a fundamental problem of triggers sharing state with the main macro, and it's either have one or the other.

```lua
-- ❌ WRONG
function OnTerritoryChange()
    yield("/e Territory changed!")  -- This will fail!
end

-- ✅ CORRECT
function OnTerritoryChange()
    Engines.Native.Run("/e Territory changed!")
end
```