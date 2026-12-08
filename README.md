# Fast Vent

A Stationeers mod that adds two vents:

The **Fast Vent** and the **Pressure Relief Vent**.  I made these vents to make my airlock not take as much time to pressurize or depressurize.  

Needs BepInEx with [StationeersLaunchPad](https://github.com/StationeersLaunchPad/StationeersLaunchPad).
In multiplayer every player needs the mod.

## Fast Vent

This vent has a setting which can make it move air inward or outward at 1..20 times the amount of a normal vent, however, has the size of the Active Vent.

## Pressure Relief Vent

This vent holds air inside of it up to 5 MPa.  It contains an internal volume the same as a Small Inline tank.  This way it fits nicely in a 1x1x1 small airlock, and can speed up the pressurization process, since active vents (including the **Fast Vent**) work faster when the pipes have enough air in them.  This vent looks like the passive vent, but acts like a pressure relief valve set to 5MPa.  So when the active vent sucks air, it can suck in air through the valve.  But then when the active vent puts air back into the pipes, the air will stay in the pipe until it reaches 5MPa.

I imagine this vent can be useful in other places, but I limited it to holding 5MPa so that I won't feel the urge to use it in many other atmospherics in the game.

## Building

`dotnet build -c Release` builds `FastVent.dll` and copies it, `About/` and `GameData/` to
`Documents\My Games\Stationeers\mods\FastVent\`.

## License

[AGPL-3.0-or-later](LICENSE), as IC10 Bench.

## Attribution

A bit of usage of AI was used during the production of this mod, since this was my first mod I made that added a real new device, and completely on my own (not modding someone else's mod).

I basically had it write most of the code, with me complaining to it a bunch.  I then made some minor tweaks to it to get it well enough for me.