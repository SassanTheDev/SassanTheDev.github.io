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

I wanted to make a game that takes positioning mechanics of "cross the road" games and mixes it with "tower defense" games and still be fun to play and accesible.

You can play the game on browser **[here!](https://sassanthedev.itch.io/relay-rush)**

![Trailer](/images/relay-rush-trailer.gif)

# Responsibilities
- Designing the game mechanics
- Designing levels
- Writing & maintaining GDD
- Programming the game
- Creating the art assets, audio & soundtracks
- Creating UI


# Grid based movement

Grid movement forces players to commit to decisions, making every tile a tactical choice instead of allowing continuous dodging. This design choice made me realize that limitations can often inspire creativity. I implemented movement cooldowns that vary depending on the package the player is carrying and the type of tile they are standing on. 

The first challenge while developing this mechanic was to determine which tiles are passable since I didn't use a physics based collision as it was a grid movement that snaps the character to the destination point.

Fortunately Godot tilemaps has a built-in feature that allows for custom attributes addition to each tile. I named each passable tile (e.g. normal, mud etc.) and used a function that returns the type of the tile the player intends to move toward to. If it's one of the passable ones then the player can move otherwise it will block the movement.

# Resources

At first I wanted to have 3 resources that players watch for: health, energy and time. After iterating on the idea and playtesting the game I realized I can add continuous discharge to energy instead of having two different parameters, making it easier for the players to keep track of their resources.

# Enemies

I created 2 different types of enemies for this game, a turret and a mortar. The turret shoots projectiles that upon imacting with the player would deal damage while mortar bullets have a delayed landing on the highlighted area. I added a timer with a resource to each enemy type so it's easy to change the intervals, projectile speed and the amount of damage it deals for further balancing.

# Power ups & charging stations

The health powerup would fill the health to the max and the charging station would charge the batteries.


# Packages

To increase replayability and add a little challenge to the game. Each time you pass a level you need to deliver a different type of package in the same level.

# Tiles

Tiles play an essential role into designing the level in this game. They don't just act as decoration but they have gameplay mechanics implemented within them. Each tile determines how much energy you will spend when standing on it as well as how fast can you move.

