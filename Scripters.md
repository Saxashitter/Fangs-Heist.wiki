# HeistHook

**HeistHook** is the main way of loading your code into the behavior of Fang's Heist. It is mainly used for Lua scripters, and it's meant to help make Fang's Heist mods without any hacky function overriding or whatever.

### Example of loading a hook.
```lua
local OVERRIDDEN = false

local function loadSupport()
	if not HeistHook then return end
	if OVERRIDDEN then return end
	OVERRIDDEN = true

	HeistHook.addHook("EscapeStart", function(starter)
		print("G-G-G-GO! GO! GO!")
	end)
end

loadSupport()

addHook("AddonLoaded", do
	loadSupport()
end)
```

# Hooks
### GameInit:
- Runs after the gametype is initalized.
- No arguments are passed.

### PlayerInit:
- Runs after the player has been initalized.
- Arguments: ```player (player_t)```

### GameLoad:
- Runs after the gametype spawns objects.
- No arguments are passed.

### GameStart:
- Runs when pre-game ends.
- No arguments are passed.

### EscapeStart:
- Runs when escape sequences start.
- ```return true```: Stops the code from running.
- Arguments: ```starter (player_t)```

### PlayerExit:
- Runs when player runs to a exit.
- ```return true```: Stops the code from running.
- Arguments: ```exiter (player_t)```

### TimeUp:
- Runs when time runs out.
- No arguments are passed.

### GameOver:
- Runs when the game ends.
- ```return true```: Stops the game from ending.
- No arguments are passed.

### PlayerDamage:
- Runs after a player hits another via FangsHeist.damagePlayers
- Arguments: ```hitter (player_t), damaged (player_t)```

### PlayerHit:
- Runs before the hit code in Player/Scripts/PVP.
- ```return true```: Stops the code from running.
- Arguments: ```hitter (player_t), damaged == (player_t), speed == (bool/fixed_t)```
- NOTE: ```speed``` is false if the player wasn't hurt. Otherwise, it returns a fixed value.

### Round2:
- Runs when the player heads to the teleporter for the second part of Final Demo stages.
- ```return true```: Stops the code from running.
- Arguments: player (player_t)

### Music:
- Returns the appropriate music that should be playing.
- return string: Overrides the music that's supposed to be playing with the returned string.
- Arguments: ```song == string_t```