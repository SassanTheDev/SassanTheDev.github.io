---
title: "Relay rush"
permalink: /personal-projects/relay-rush
author_profile: true
---
---

# Overview

<ul>
  <li><b>Genre:</b> arcade, adventure, puzzle, 2D, Top-Down</li>
  <li><b>Team size:</b> Solo project</li>
  <li><b>Timeline:</b> 1 month</li>
  <li><b>Released:</b> June 2026</li>
  <li><b>Platforms:</b> Web browser</li>
  <li><b>My role:</b> Solo developer</li>
  <li><b>Tools:</b> Godot, Libresprite, Ableton Live, Microsoft Word, Microsoft Excel, Photoshop</li>
</ul>

Relay Rush is a 2D top-down arcade puzzle game that combines the positioning and movement challenges of classic road-crossing games with elements of tower defense genre, but this time you're the one passing the towers!

The player navigates grid-based levels while managing energy, avoiding enemy attacks, and delivering packages. The goal was to create a game that was accessible to pick up, while offering enough challenge and variation to encourage replay.

I developed the project independently over one month, taking responsibility for the complete production process: gameplay programming, level design, game design documentation, visual assets, audio, music, and UI.

You can play the game on browser **[here!](https://sassanthedev.itch.io/relay-rush)**

![Trailer](/images/relay-rush-trailer.gif)

# Responsibilities
- **Gameplay programming:** Grid movement, player resources, enemy behaviour, collisions, and gameplay interactions.
- **Game architecture:** Scene management, event communication, and reusable configuration resources.
- **Level design:** Designing grid-based environments, tile behaviour, and gameplay challenges.
- **Game design:** Writing and maintaining the Game Design Document.
- **Art and UI:** Creating visual assets, menus, HUD elements, and other interface components.
- **Audio:** Producing sound effects and soundtrack.

### 1. Grid-Based Player Movement

The core gameplay is built around movement on a 32 × 32 pixel grid.

Player input determines a target position one tile away in the selected direction. A movement cooldown controls how frequently the player can issue movement commands. The destination tile is then checked before the player is moved.

The environment uses custom TileSet data to identify tile types. The `EnvironmentManager` retrieves the tile's custom `type` property, and the player uses that information to determine whether the destination is traversable and how much energy the move consumes.

This allowed tile behaviour to be configured through the editor rather than relying entirely on hardcoded tile checks.

### 2. Player Resources and Package Configuration

The player has two primary survival resources: health and energy.

Energy is continuously consumed while the player is idle and is also depleted through movement. Different terrain types have different movement energy costs, making route selection part of the gameplay challenge.

I also implemented different package configurations using custom Godot Resources. Package changes load a different player configuration, allowing gameplay parameters such as energy consumption and movement cooldown to be configured independently of the player logic.

During development, I considered adding movement-speed variation based on package and terrain type. I did not implement that feature in the released version; the implemented terrain variation affects energy consumption.

### 3. Enemy Behaviour

I implemented two enemy types with different attack patterns.

**Turret**

Turrets periodically create and fire projectiles. Their behaviour is configured through a custom Resource containing parameters such as projectile speed, firing cooldown, damage, lifetime, and initial delay.

When a projectile hits the player, it applies damage and updates the HUD.

**Mortar**

Mortars use a delayed area attack. A visual indicator communicates the intended landing area before the projectiles arrive, giving the player an opportunity to react.

The mortar uses timers to manage its warning phase, projectile launch, and reload cycle. Its configuration includes attack distance, timing, and damage values.

These two enemy types create different movement and positioning challenges without requiring the player to learn entirely different control systems.

### 4. Power-ups and Gameplay Interactions

I implemented power-ups to support the resource-management loop.

The health power-up restores the player's health to its maximum value when collected. Charging stations replenish the player's energy.

These interactions give the player opportunities to recover resources and make decisions about how to approach each level.