# Atmospheric Disasters 0.6.0 — Experimental Alpha

Dynamic weather and destructive natural disasters for Minecraft Java Edition 26.3 and Fabric.

## New in this release

- Modeled Doppler radar overlays with reflectivity and radial velocity.
- Short-term arrival estimates for approaching events.
- Tsunamis with real coastal water placement and swimmer currents.
- Landslides that move exposed soil downhill.
- Blizzards with accumulating snow and freezing damage.
- Wildfires with real ignition, smoke, and wind-biased additional spread.
- Roof and wall checks that reduce wind and cold exposure.
- New F10 hazard controls, commands, and configuration toggles.

The release also includes tornadoes with airborne blocks and water, hurricanes, storm surges, whirlpools, volcanoes, earthquakes, flash floods, portable monitoring instruments, and administrative controls.

## Requirements and installation

Use Minecraft Java Edition 26.3, Java 25, Fabric Loader 0.20.1 or newer, and Fabric API 0.169.4+26.3. The development checks used Loader 0.20.1.

Install atmospheric-disasters-0.6.0.jar and Fabric API in the mods folder on both the client and server. Remove the previous Atmospheric Disasters JAR before installing this version. Source archives are optional developer downloads.

Press F10 for the operator control center. Administrative actions need Allow Commands in singleplayer or game-master operator permission on a server. Portable radar is available for survival monitoring.

## World damage and current limits

Back up worlds and begin with a disposable test world. Disasters can kill players, destroy blocks, flood terrain, and spread lava or fire. Stopping an event does not undo placed hazards. Native fluid flow and fire can continue afterward and are not fully covered by rollback.

This is an experimental alpha using simplified game physics. Radar and forecasting are derived from the simulation. Manual client visual inspection, full multiplayer validation, and extended performance testing remain outstanding.

## Validation

The development build passed 22 unit tests and the disposable-server integration suite, including permission checks, actual soil and snow changes, tsunami water placement, wildfire ignition, and shelter checks.

## Downloads

- atmospheric-disasters-0.6.0.jar is the playable mod.
- atmospheric-disasters-0.6.0-sources.jar contains Java sources for development tools.
- atmospheric-disasters-0.6.0-source.zip contains the full buildable GitHub project with README and license.

Project code and original procedural assets use the MIT license. See the source package for third-party notices.

NOT AN OFFICIAL MINECRAFT PRODUCT. NOT APPROVED BY OR ASSOCIATED WITH MOJANG OR MICROSOFT.
