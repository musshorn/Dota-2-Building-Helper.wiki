This will run you through a location-specific building process. Instead of letting the player chose the location of the building you can just make it at a location with no need for a builder.

| Args                 | Type     | Description           |
|----------------------|----------|-----------------------|
| Player               | Handle   | **Required** Handle to the player who will own this building |
| Name                 | String   | **Required** String Unit name as found in npc_units_custom.txt |
| Location             | Vector   | **Required** Vector of the location where the building should be spawned |
| SnapToGrid           | Bool     | **Required** Bool whether the unit should snap to the gridnav grid |
| BlockGridNav         | Bool     | **Required** Bool whether the unit should block gridnav squares |
| Size                 | Int      | **Required** The n by n number of gridnav squares the building should occupy |


### Example

Lua:
```
function build( keys )
  local player = keys.caster:GetPlayerOwner()
  BuildingHelper:PlaceBuilding(player, "npc_barracks", keys.caster:GetAbsOrigin(), true, true, 5)
end