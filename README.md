# AtmosphericDisasters
A Minecraft Fabric mod featuring dynamic weather and destructive natural disasters, including tornadoes, hurricanes, storm surges, volcanoes, earthquakes, and flash floods. Experimental alpha.# Atmospheric Disasters

Dynamic weather and destructive natural disasters for **Minecraft Java Edition 26.3**, built with Fabric.

**Version 0.7.1 · Experimental release · MIT license**

**NOT AN OFFICIAL MINECRAFT PRODUCT. NOT APPROVED BY OR ASSOCIATED WITH MOJANG OR MICROSOFT.**

> **Back up your worlds before playing.** Disasters can kill players, remove blocks, flood terrain with real water, and spread real lava. Start in a disposable world. Stopping a disaster does not undo its damage, and rollback is not a replacement for a backup.

## Features

- **Regional weather:** temperature, pressure, humidity, wind, fronts, moving precipitation, clouds, and weather sounds.
- **Thunderstorms:** ordinary and severe thunderstorms, multicells, squall lines, supercells, lightning, and damaging hail.
- **Tornadoes:** EF0–EF5 intensity, moving funnels, wind forces, terrain damage, and potentially lethal exposure. Tornadoes lift actual source blocks and water, carry them through spinning helical paths, and release falling debris.
- **Tropical cyclones:** tropical depressions, tropical storms, and category 1–5 hurricanes with eyes, rainbands, ocean strengthening, land weakening, and exposed-ground erosion.
- **Storm surges:** real water rises over eligible low coastal terrain and flows inland. Surge estimates account for onshore wind, pressure, fetch, sampled shelf depth, approach, and a simplified tide.
- **Whirlpools:** water currents pull swimmers inward and downward, with drowning hazards.
- **Volcanoes:** generated volcanic terrain and real lava vents. Small eruptions fill and overflow; larger eruptions add pressure blasts and airborne lava bombs.
- **Earthquakes:** magnitude- and depth-dependent shaking, structural damage, wave delays, and smaller delayed aftershocks.
- **Flash floods:** rainfall and soil wetness feed real-water flooding along sampled low drainage paths.
- **Monitoring:** ten craftable portable instruments, survival radar, weather readings, and warnings.
- **Administration:** an F10 control center, dedicated earthquake and flash-flood pages, active-event management, configurable damage, emergency stop, and bounded rollback.

These are game-oriented simulations. They are not validated scientific models or tools for real-world weather prediction. See [implementation status](docs/STATUS.md) for feature limits.

## Requirements

| Component | Target version |
| --- | --- |
| Minecraft Java Edition | 26.3 |
| Java | 25 |
| Fabric Loader | 0.20.1 or newer; developed against 0.20.1 |
| Fabric API | 0.169.4+26.3 |
| Atmospheric Disasters | 0.7.1 |
(Fabric Loader or Fabric API are not needed if you are using NeoForge)

Install the mod and Fabric API on **both the client and server**. Other Minecraft versions are unsupported. No external shader pack is required. Optional-mod compatibility has not been fully validated; see [compatibility notes](docs/COMPATIBILITY.md).

## Installation

1. Back up any worlds you intend to use.
2. Create a separate Fabric profile for Minecraft 26.3 using Java 25.
3. Download `atmospheric-disasters-0.5.1.jar` from the project's published release, or build it from source below. In the public release bundle, the playable JAR is in `release/`.
4. Put the mod JAR and the matching Fabric API JAR into the profile's `mods` folder. For multiplayer, install them on the server and each client.
5. Start Minecraft and create a disposable test world.

Use the normal mod JAR to play. The `-sources.jar` is for development and does not belong in `mods`.

The first launch creates:

```text
config/atmospheric_disasters.json
config/atmospheric_disasters-client.json
```

Example configurations are included in [config](config).

## Getting started

Press **F10** to open the Atmospheric Control Center. Enable Allow Commands in singleplayer; on a server, the changing controls require game-master operator permission, normally level 2. The key can be rebound in Minecraft Controls.

Use the menu to spawn events, inspect active disasters, adjust settings, or open the dedicated **Earthquake Control** and **Flash Flood Control** pages. The server checks permissions for every administrative action.

For survival monitoring, craft and use a weather radar or weather station. Instruments are portable items in this alpha, rather than placeable machines. Recipes use iron, glass, redstone, and device-specific components; inspect the included recipes or use a recipe viewer.

### Quick commands

Run destructive examples only in a test world:

```text
/atmosphere conditions
/atmosphere storm SEVERE_THUNDERSTORM
/atmosphere tornado 2 at 100 200
/atmosphere hurricane 1
/atmosphere whirlpool at 100 200
/atmosphere earthquake 5 depth 10
/atmosphere flashflood at 100 200
/atmosphere volcano locate
/atmosphere list
```

Coordinates are world X/Z coordinates. Whirlpools need loaded water at least three blocks deep. Flash floods select eligible low drainage terrain; spawning one on a high dry ridge does not guarantee flooding.

EF4/EF5 tornadoes, category 4/5 hurricanes, magnitude 7+ earthquakes, and VEI6+ eruptions require the `confirm` suffix. The default maximum VEI is 6, so VEI7/8 require configuration changes. Most manually spawned events develop over time unless maximum-strength mode is enabled.

See the [complete command reference](docs/COMMANDS.md) for event modification, volcano controls, permissions, and setting names.

### Stopping events and restoring damage

```text
/atmosphere remove <id>
/atmosphere clear
/atmosphere emergency
/atmosphere rollback <id>
/atmosphere rollback all
```

`remove` stops one event; `clear` stops storms in the current dimension. `emergency` stops storms across dimensions and stops eruptions. Existing floodwater, lava, fires, and terrain changes can remain.

Rollback attempts to restore recorded direct block changes and skips conflicting changes. Its journal is bounded; unloaded changes may need a retry. Secondary fluid flow, fire, entity damage, and third-party effects are not fully covered. Restore a world backup when you need complete recovery.

## Configuration

The default world preset is **Realistic**, and the default graphics preset is **Medium**. Severe natural events are deliberately infrequent.

Server settings control disaster frequency, intensity ceilings, destruction, flooding, lava, wind forces, entity damage, debris limits, and simulation budgets. Client settings control visual and audio options; they do not change server damage.

Edit the server JSON and use `/atmosphere reload`, or use supported menu and command settings. Configuration reload clears the regional atmosphere grid while preserving active disasters.

### Maximum-strength events

Enable this to make newly spawned events use configured intensity ceilings:

```text
/atmosphere settings maxEF 5
/atmosphere settings maxCategory 5
/atmosphere settings maxVEI 8
/atmosphere settings maxMagnitude 9.5
/atmosphere settings maxStrengthByDefault 1
```

This changes intensity, not spawn frequency, and does not upgrade existing events. Effective-intensity confirmations still apply. Natural weakening, lifespans, protected-block rules, and shared performance caps remain in effect.

A ready-made [maximum-strength example](config/maximum-strength-example.json) is included. With the game or server stopped, copy it over that profile's `config/atmospheric_disasters.json` to use its settings. See the [maximum-strength guide](docs/UPDATE-0.4.0.md).

### Observation settings

```text
/atmosphere destruction DISABLED
/atmosphere settings entityDamage 0
/atmosphere settings windForces 0
/atmosphere settings flooding 0
/atmosphere settings lavaDamage 0
```

These reduce the mod's hazards but do not remove existing water, lava, or fire, or disable vanilla drowning and fall damage. Creative or spectator mode in a disposable world is recommended for inspection.

## Performance and limitations

Simulation uses bounded regional cells, block/probe budgets, particle limits, and debris caps. Events do not force-load their paths; detailed effects depend on loaded chunks. Runtime state and the rollback journal are saved in the world's `data/atmospheric_disasters.json`.

Native Minecraft water and lava keep flowing after placement and can add significant ticking work beyond the mod's direct placement budget. Running many extreme events together can reduce performance.

Current limitations include:

- Particle-based clouds and funnels rather than a true volumetric renderer.
- Simplified water parcels, wind fields, storm tracks, earthquake attenuation, and drainage sampling.
- No complete ocean, watershed, rigid-body, or real-world forecasting model.
- Volcano terrain generates in new chunks; existing terrain is not automatically regenerated.
- No tested claim-mod-specific protection adapters.
- Manual visual inspection, full multiplayer validation, shader compatibility, and extended performance testing remain incomplete.

No specific FPS or server TPS is guaranteed. Review [feature status](docs/STATUS.md), [validation](docs/TESTING.md), and [compatibility](docs/COMPATIBILITY.md) before using an important world.

## Build from source

Install **JDK 25**, then run from the project directory:

Windows PowerShell:

```powershell
.\gradlew.bat build
```

Linux or macOS:

```sh
chmod +x gradlew
./gradlew build
```

Build outputs appear in `build/libs/`. The wrapper downloads Gradle 9.8.2 using a pinned SHA-256 checksum. Fabric Loom 1.19.7 resolves the required dependencies. Minecraft 26.3 is unobfuscated; this project does not use Yarn/intermediary mappings.

### Development and tests

```powershell
.\gradlew.bat test
.\gradlew.bat runClient
```

Development validation passed 18 unit tests, with separate disposable-server checks covering permissions, destruction, persistence, debris, earthquakes, flooding, and volcanic lava. Those checks do not establish complete gameplay or visual validation.

The optional Windows integration runner is:

```powershell
.\tools\Test-Disposable.ps1 -AcceptMinecraftEula
```

Use it only if you accept the [Minecraft EULA](https://www.minecraft.net/eula). It creates an isolated flat test world and uses a separate integration-test mod that is excluded from the release JAR. Never substitute an important save for its test directory.

`runClient` uses `run/client-run`. Override development run locations with `-PatmosphereRunBase=<path>` where supported. Local logs and test reports can contain machine paths; review them before sharing.

Checked-in assets are ready to use. Regenerating procedural assets requires Python, Pillow, NumPy, and soundfile; players do not need these packages.

## Reporting issues and contributing

When reporting a bug, include:

- Mod, Minecraft, Fabric Loader, and Fabric API versions.
- Whether it happened in singleplayer or on a dedicated server.
- Steps to reproduce, relevant settings, and other installed mods.
- A relevant log excerpt or crash report, after removing personal paths, server addresses, credentials, and chat content.

Use a disposable world to reproduce destructive behavior. For contributions, explain the behavior being changed, keep simulation work bounded, and run relevant checks. Describe any gameplay or multiplayer checks you could not perform.

## Documentation

- [Commands and settings](docs/COMMANDS.md)
- [Feature status and limitations](docs/STATUS.md)
- [Validation status](docs/TESTING.md)
- [Compatibility](docs/COMPATIBILITY.md)
- [Earthquake and flash-flood menu guide](docs/UPDATE-0.5.1.md)
- [Earthquakes, flash floods, and surge assumptions](docs/UPDATE-0.5.0.md)
- [Real fluids and maximum-strength settings](docs/UPDATE-0.4.0.md)
- [Tornado block and water pickup](docs/UPDATE-0.3.0.md)
- [Wind damage and whirlpools](docs/UPDATE-0.2.0.md)
- [Publication privacy notes](docs/PUBLICATION-PRIVACY.md)

## License and acknowledgments

Project code and original procedural assets are distributed under the [MIT License](LICENSE). MIT permits reuse, modification, redistribution, and commercial use subject to its notice requirements, and includes warranty and liability disclaimers.

Minecraft and third-party dependencies retain their respective licenses. See [third-party notices](docs/THIRD-PARTY-NOTICES.md). Distribute the mod, not Minecraft game binaries or a bundled modded copy of the game. Scientific references in the update guides explain model assumptions; they do not imply endorsement or validated predictive accuracy.

