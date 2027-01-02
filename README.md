# Torque & Terrain

A realism mod for Farming Simulator 25 by Kijbev Modding.

Torque & Terrain changes how weight, power, grip and ground behave in Farming Simulator 25. The same rules apply to every machine of a class, and each type of ground has its own moisture. Values come from published agricultural engineering data where available, and from the vehicle data already in the game.

## Download

Download `FS25_TorqueAndTerrain.zip` from the [latest release](https://github.com/Kijbev/FS25_TorqueAndTerrain/releases/latest). Put the zip, without unpacking it, in `Documents\My Games\FarmingSimulator2025\mods`, then activate Torque & Terrain when you start or load a savegame.

In multiplayer, every player needs the same zip. The game does not download it for players who join, so share the link to this page with them.

## Features

- Acceleration follows engine power against the combined weight of the machine and its implements or trailers.
- Rolling resistance rises on soft and wet ground.
- Machines sink into soft, wet soil.
- Grip depends on the weight on each wheel.
- Implements load the engine according to the soil and crop they work.
- Each type of ground gets wet in rain and dries out over days.
- Soil freezes in a cold spell.
- Wheels compact moist field soil, and the compaction is saved with your savegame.
- The compaction map (Right Ctrl + C) shows soil compaction on the minimap.
- Crops yield less where the soil is compacted.
- Handbrake, all-wheel drive and differential locks on their own keys.
- Without the handbrake, a machine can roll on a slope: a CVT or hydrostatic machine once its engine is off, a machine with gears in neutral. With the engine off, the steering still turns, slowly.
- Field/Road drive mode on hydrostatic work machines (Work/Travel on loaders).
- Field and road tire pressure on machines with PTG or VarioGrip and on self-propelled slurry applicators.
- Twin tires on tractors and self-propelled farm machines run at a lower pressure than single tires.
- Hydraulics need a running engine and move only when you command them.
- The three-point linkage can rest at hitch height.
- Most tools lowered on the three-point linkage keep their working height above the ground when the tractor sinks in.
- Hitched trailers brake when you brake or set the handbrake. Off the throttle, a CVT tractor brakes its trailers just enough that they slow with it.
- Eject an unfinished bale from a baler.
- Diesel and DEF use follow the engine load. On diesel machines, the base game's Fuel Usage setting has no effect.
- A machine with a diesel engine wears faster while its PTO readout is red.
- Vehicle Info Panel for drivetrain, wheel slip, weight, ground, tire pressure, PTO load and fuel use per hour, per hectare or per ton.
- Load readout on telehandlers, front loaders and forklifts.
- Panels can be moved in the cab.
- AgriWeather Panel with forecast, soil moisture and a rating for each field job.
- Rain, wind, mud and footsteps follow the weather and the ground.
- Settings for panels, messages, warnings and rain density in the game's settings menu.
- AI helpers drive with base-game physics unless Torque & Terrain is turned on for them in the settings (by the host in multiplayer).
- Checks at load for other mods that change the same areas of the game and names the ones it finds in a message, so you can decide which mods to keep active.
- Right Ctrl + F12 opens the Kijbev help panel with the keys of every active Kijbev mod.
- Multiplayer supported.

## Guides

- [User's Guide](https://kijbev-modding.com/docs/torque-and-terrain-users-guide.pdf), also in [Deutsch](https://kijbev-modding.com/docs/torque-and-terrain-users-guide-de.pdf) and [Français](https://kijbev-modding.com/docs/torque-and-terrain-users-guide-fr.pdf): keys, panels, settings, and how Torque & Terrain changes driving and fieldwork.
- [Under the Hood](https://kijbev-modding.com/docs/torque-and-terrain-under-the-hood.pdf): the physics and published data behind it.
- [Mod page](https://kijbev-modding.com/mods/torque-and-terrain) on kijbev-modding.com.

## License

Torque & Terrain is free to use, but it is not open source. You may use it in single player and multiplayer, including on rented servers, and show it in videos and streams. Without written permission from Kijbev Modding, you may not upload it anywhere else, publish changed versions, or reuse its files. The full terms are in [LICENSE.md](LICENSE.md).

## Questions and bug reports

Open an issue on this page, or write to kijbev-modding@proton.me. For a bug, the game's log file helps: `Documents\My Games\FarmingSimulator2025\log.txt`.

Farming Simulator is a trademark of GIANTS Software GmbH. Torque & Terrain is not made, endorsed or supported by GIANTS Software.
