# SOC definition

In your map header, you can easily make your map supported for Heist with these very simple variables that you can add onto your map.

### Example
```Level 1
Name = F.D. Greenflower
Lua.FH_DisableRetakes = true
Lua.FH_EscapeLinedef = 1
```

# Variables
### FH_DisableRetakes
- Disables Retakes in your map, if set to ```true```

### FH_EscapeOnStart
- Gives out the sign to a random player on spawn, then starts the escape sequence.

### FH_LastManStanding
- Enable to make sure the match ends when only one team is left alive.

### FH_Time
- Sets the time for the escape sequence in seconds.

### FH_HellStage
- This is only used for Final Demo stages to have the Round 2 asset work.
- This requires additional modifying of the map.

### FH_EscapeTheme
- Sets the song to be used during Escape.

### FH_EscapeHurryUp
- Set this to ```false``` to disable the Hurry Up song from playing.

# Linedefs
### FH_EscapeLinedef
- Triggers on Escape

### FH_TimeUpLinedef
- Triggers when Time runs out

### FH_GameStartLinedef
- Runs when Pre-Game ends