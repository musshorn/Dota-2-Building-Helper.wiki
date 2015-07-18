## BuildingHelper:AddBuilding( keys )


This will run you through a "standard" building process. So basically, everything you see here: http://gfycat.com/ThickGleamingIslandwhistler

It should be called in a generic function that runs on every buildings `OnSpellStart`

Eg

```
	"OnSpellStart"
	{
		"RunScript"
		{
			"ScriptFile"			"scripts/vscripts/abilities.lua"
			"Function"				"build"
		}
	}
```

The `keys` arg will have a heap of callbacks attached to it which are really handy for running game events when buildings hit certain events.

