This will run you through a location-specific building process. Instead of letting the player chose the location of the building you can just make it at a location with no need for a builder.

| Args                 | Description           |
|----------------------|-----------------------|
| Location             | **Required** Vector containing a world position where the building will be placed. This will be snapped to the gridnav. |
| keys                 | **Optional** If this is being called from an ability then you can just pass the keys table here and ignore some of the optionalArgs |
| optionalArgs         | **Optional** This is a table that contains some additional parameters to supplement/control the building. |

OptionalArgs may specify any or none of the following

| OptionalArgs         | Description           |
|----------------------|-----------------------|
| abilityName          | **Optional** The name of the build ability where BH can look up values (eg max health, scale, size etc). This is required if it's not being cast from a build ability |
| instant              | **Optional** bool value. Defaults to false, if set to true the building is instantly built. |
| pID                  | **Optional** Player ID of the owner. If this was cast by a unit it will inherit the casters player ID.  |


### Example 1. 
In `npc_abilities_custom.txt`

```
	"build_rocket_launcher"
	{
		// BuildingHelper info
		"Building"					"1"
		"BuildingSize"					"2"
		"BuildTime"					"4.0"
		"AbilityCastRange"				"200"
		"UpdateHealth"					"1"
		"Scale"						"1"
		"MaxScale"					".5"
		"PlayerCanControl"				"1"
		
		"UnitName"					"npc_dota_hero_tinker"
	}
```

And in Lua

```
Timers:CreateTimer(1.0, function ( )
	local args = {}
	args.abilityName = "build_rocket_launcher"
	args.instant = true
	args.pID = npc:GetMainControllingPlayer()

	local callbacks = {}

	BuildingHelper:PlaceBuilding(npc:GetAbsOrigin(), callbacks, args)

	return 1.0
end)
```

Results in http://gfycat.com/HilariousAnxiousAmazonparrot


### Example 2
`npc_abilities_custom.txt` as default

In Lua

```
function build( keys )
  BuildingHelper:PlaceBuilding(keys.caster:GetAbsOrigin(), keys)
end
```

Results in http://gfycat.com/FinishedInsignificantGreendarnerdragonfly