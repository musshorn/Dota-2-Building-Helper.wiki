Function to remove a building and clear the gridnav associated with it.

`building:RemoveBuilding( bForcedKill )`

| Args                 | Type     | Description           |
|----------------------|----------|-----------------------|
| bForcedKill          | bool     | **Required** Passed through to https://developer.valvesoftware.com/wiki/Dota_2_Workshop_Tools/Scripting/API/CDOTA_BaseNPC.ForceKill |

### Example

Lua

```
function SampleRTS:OnEntityKilled( keys )
  -- Only buildings will have a RemoveBuilding function
  if killedUnit:RemoveBuilding() ~= nil then
    killedUnit:RemoveBuilding(false)
  end
end
```
