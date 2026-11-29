# Fusion Thruster

A Factorio 2.0 mod (version 0.2.1) for Space Age that adds a second thruster for space platforms and a fusion reactor variant that produces its fuel. The thruster burns fusion-plasma with water as oxidizer; the reactor turns water into fusion-plasma.

## What it does

- `fusion-thruster` ("Fusion Thruster") is a thruster entity with 1000 health, a 180-unit fusion-plasma fuel box and a water oxidizer box. Its pipe connections use the custom `plasma-thruster` category, so ordinary pipes do not attach.
- `thruster-fusion-reactor` ("Thruster Fusion Plasma Reactor") copies the Space Age fusion reactor, outputs `fusion-plasma`, takes water in, and sets `max_fluid_usage = 1`. Its `surface_conditions` require gravity 0 to 0.
- Both are unlocked by one new technology, `fusion-thruster`, whose prerequisite is the vanilla `fusion-reactor`. It costs 2000 units and one of each of the ten science packs, planet packs included.
- Thruster recipe, 30 s: 10 electric engine units, 50 steel plates, 50 pipes, 50 iron gear wheels, 50 quantum processors, 50 tungsten plates, 100 superconductors. Reactor recipe, 60 s: 100 quantum processors, 50 tungsten plates, 100 superconductors.
- Seven startup settings set min and max `fluid_volume`, `fluid_usage` and `effectivity`, plus the `fuel_value` for `fusion-plasma` (string setting, default `1MJ`).
- If `plasma-duct` is installed, `data.lua` clones that mod's duct into `thruster-plasma-duct`: 100 fluid volume, `plasma-thruster` category, gravity 0 to 0, unlocked by the existing `plasma-duct` technology.

## How it works

There is no `control.lua`: prototypes only, so nothing runs at runtime and every number is fixed at load time.

`data.lua` requires the two entity files, overwrites `data.raw.fluid["fusion-plasma"].fuel_value` from the startup setting, extends the technology, then builds the optional duct clone inside `if mods["plasma-duct"]` using `table.deepcopy` on the other mod's item, pipe and recipe.

`prototypes/entity/fusionthruster.lua` deep-copies the vanilla thruster and keeps its behaviour, changing what the mod needs: `collision_box`, `tile_buildability_rules` (a solid footprint plus a plume column that must sit over empty space), a six-frame `graphics_set` with four `working_visualisations` named `pipe-1` to `pipe-4`, three `plumes` smoke layers, and the two fluid boxes. Connection sprites are switched on by `enable_working_visualisations`, so inlets appear only with a pipe attached. `min_performance` and `max_performance` come from `settings.startup`.

`prototypes/entity/thrusterfusionreactor.lua` does the same to `data.raw["fusion-reactor"]["fusion-reactor"]` and pulls graphics from `fusion-thruster-reactor-pictures.lua`, which layers one new sprite over Space Age's reactor shadow, glow and eight connection sprites through `util.sprite_load`.

| Path | Purpose |
| --- | --- |
| `data.lua` | requires prototypes, fluid fuel value, technology, optional plasma-duct clone |
| `settings.lua` | seven startup settings |
| `prototypes/entity/fusionthruster.lua` | thruster entity, item, recipe |
| `prototypes/entity/thrusterfusionreactor.lua` | reactor entity, item, recipe |
| `prototypes/entity/fusion-thruster-reactor-pictures.lua` | reactor graphics set |
| `locale/en/locale.cfg`, `locale/zh-CN/` | display names and descriptions |

## Install

Drop the folder into the Factorio `mods` directory and enable it with Space Age 2.0. The settings are startup-only, so they are chosen before a load.

Source is MIT licensed (`LICENSE`, copyright 2024 drhaber). The changelog ends at 0.2.1, dated 10 December 2024, on graphics work for the plasma pipe connections.
