# lfo-bleak

THE BLEAK utility - full overlay: ESP, taser aimbot, map ESP, coin collector, gate helper, Bleak assist, movement, and HUD.

## Loadstring

```lua
loadstring(game:HttpGet("https://raw.githubusercontent.com/levifto1120/lfo-bleak/main/bleak.lua"))()
```

## Features

- ESP tab: ESP Master with Bleak ESP, Survivor ESP, Boxes, Names, Distance, Health Bar, Tracers, Role Tag (BLEAK / SURVIVOR), Status (dead, ghost, holding, grabbed, downed, charge, taser), Closest First, Max Distance, Box / Tracer Thickness, Radar + Radar Range, FOV Circle + FOV Opacity
- Taser tab: Aimbot with Aim Key (click the row, then press any key or mouse button), Smoothing, Aimbot FOV, Prediction, Max Distance, Visibility Check, Auto Shoot; Triggerbot with Trigger Key, Trigger Radius, Always Shoot
- Map ESP section: Gates and Doors (OPEN / SHUT state), Tasers (live pickups), Taser Spots, Coins, Pickups, Spawns / Exits, Bleak Spawn, Labels, Route Lines, Max Distance, Route Thickness
- Gate Helper: Auto-Close Near Bleak toggle + Close Radius slider
- Coin Collector: Pickup Range slider (collects nearby coins via `Remotes.Coin`)
- Bleak tab: Bleak Assist Master with Auto Lunge + Lunge Vis Check + Lunge Range, Auto Grab + Grab Range, Auto Charge, Auto Throw + Throw Power + Throw Range, Auto Unique
- Move tab: Speed Multiplier on `BaseSpeed`, Jump Power, Infinite Dive, No Ragdoll, Fullbright, Max Zoom (`CameraMaxZoomDistance`), Freecam + Freecam Speed slider + Freecam Toggle Key
- Round tab: HUD Overlay with Role Notifier, Round Timer, Survivors Left, Spectate ESP
- Config tab: Auto Load Config, Config Name, Saved Configs dropdown, Save / Load / Delete / Refresh, Unload Script
- Mouse unlocks while the menu is open and restores the game's cursor when closed
- Reload-safe: prefs carry across reloads, old wrappers go passthrough

## Controls

- RightShift - show / hide panel
- Top-right X - unloads the script
- Config -> Unload Script - unloads from the menu
