---
title: "The Ancient Tome: A Chronicle Unwritten"
permalink: /personal-projects/tatacu
author_profile: true
---

# Overview
<ul>
  <li><b>Genre:</b> Text-based, RPG, Turn based combat, Pixel graphics  </li>
  <li><b>Team size:</b> 1 (solo developed) </li>
  <li><b>Timeline:</b> 3 months (as a hobby project)    </li>
  <li><b>Released:</b> September 2026  </li>
  <li><b>Platforms:</b> Web browser</li>
  <li><b>My role:</b>Solo developer</li>
  <li><b>Tools:</b>Godot, Trello, Google suite, Microsoft office, Aseprite, Ableton live</li>
</ul>

**Play:** [Browser](https://immersance.itch.io/tatacu)  

**Description:** Dust Devil is a 3D arcade twin-stick shooter inspired by science-fiction desert settings such as Dune and classic arcade action games. Players explore a hostile desert, engage enemy patrols, and survive increasingly dangerous encounters while maintaining momentum across large sand dunes.
<video width="720" height="480" controls>
  <source src="/images/dust-devil-trailer.mp4" type="video/mp4">
</video>

# Responsibilities

My contributions included:

* Vehicle navigation system.
* Enemy vehicle behaviors
* Infantry system.
* Combat encounters.
* Designing the desert level.
* Creating and maintaining the Game Design Document.

# Vehicle navigation system

### Goals

Since the game is built around driving across large desert dunes, movement quality directly affected the entire player experience. A vehicle that felt too heavy would make combat frustrating, while a vehicle that was too loose would reduce player control.

The goal was to create a vehicle that:

* Responded quickly to player input.
* Smooth drifting without sacrificing control.
* Made jumping over dunes feel rewarding and satisfying.
* Supported fast arcade style gameplay.

### Root cause analysis

Given the project's limited schedule, creating a vehicle physics system from scratch was impractical so I evaluated couple of freely available vehicle physics solutions and selected the Easy Vehicle Physics plugin as a starting point. Although the plugin provided functional vehicle behavior, its default tuning emphasized realistic handling.

During playtesting I identified several issues:

Steering felt delayed.
Vehicles carried excessive momentum.
Drifting was difficult to control.
Jumping over dunes lacked excitement.

While the underlying system was technically solid, it did not support the fast-paced arcade experience we wanted.

### Solutions

Rather than replacing the vehicle system, I treated the plugin as a configurable framework and focused on redesigning its handling characteristics.

To establish clear design targets, I analyzed arcade driving games such as PAKO 2, focusing on:

- Steering responsiveness.
- Drift forgiveness.
- Momentum management.
- Airborne control.

Using these observations, I iteratively changed and adjusted numerous functions and formulas until the vehicle consistently delivered the intended player experience.

Additional effects were added to improve player feedback:

* Tire trail shaders were implemented to leave visible marks across the dunes.
* Visual feedback helped reinforce the feeling of speed and interaction with the environment.

### Results

The redesigned handling successfully shifted the experience from simulation-oriented driving to responsive arcade gameplay.

Players could quickly change direction, drift confidently through encounters, and use dunes as opportunities for expressive movement rather than obstacles.

Although built on an existing vehicle navigation framework, careful tuning transformed the system into one that supported the intended gameplay experience.

# Infantry Units

---

### Goals

Infantry units were designed to create persistent environmental pressure during exploration.

Rather than acting as individually complex opponents, they served as area-control enemies that encouraged movement and prevented long periods of safe traversal.

Design objectives included:

* Simple, readable behavior.
* Low implementation cost suitable for a game jam.
* Continuous pressure on the player.
* High encounter density.

### Root cause analysis

Early implementations used over 200 individual infantry units with a fully 3D model for each one, causing a major performance issue specially on browser version. 

The second major cost was due to removing/recreating the instances whenever one was destroyed or created.

Third issue was due to the navigation system that calculated the path for each unit separately.

### Solutions

I approached the problem through multiple iterations.

First, I changed the character models to a simpler one to reduce rendering cost.

Next, I implemented object pooling to eliminate frequent object creation and destruction during gameplay.

Finally, I redesigned encounter composition by organizing infantry into patrol groups rather than treating every unit as an independent encounter.

To keep enemy behavior predictable while remaining extensible, I designed a simple state machine with Patrol, Chase, Attack and Return states. This made enemy behavior easier to tune and allowed rapid iteration during the jam.

### Results

Grouping enemies and pooling instances significantly improved runtime performance by 75%  while maintaining combat intensity.

The final design provided continuous pressure throughout exploration without overwhelming either the player or the hardware.

# Enemy Vehicles

### Goals

While infantry controlled space, enemy vehicles were designed to create dynamic pursuit encounters.

Their purpose was to interrupt exploration and force players into high-speed combat situations that contrasted with stationary infantry encounters.

The intended gameplay experience was:

* Increased tension.
* Mobile threats.
* Continuous movement during combat.
* Greater encounter variety.

### Root cause analysis

Initially, I explored creating a custom vehicle system for enemy AI. However, given the remaining development time, this approach carried unnecessary risk. Instead, I reused the tuned player vehicle system and adapted it for AI-controlled enemies but they didn't feel dynamic or a big challenge to the player. The problem was that the enemy cars can only chase and crash into the player and lack any ability to shoot at the player.

### Exploring solutions

I evaluated two possible weapon behaviors: high fire rate with low damage, and low fire rate with high damage. Due to the limited scope of the game jam, I selected the first option, as it required less balancing effort while still creating consistent pressure on the player.

### Designing enemy vehicle

Their behavior:

* Remain inactive until the player enters their detection range.
* Chase the player across the desert.
* Continue pursuit until either the player or enemy vehicle is destroyed.

The combination of stationary infantry threats and mobile vehicle threats created different combat situations without requiring complex AI systems.

Through iterations I found the optimal detection range and chasing range, at first it was too short so the infantry wouldn't follow the player as long as we wanted but by balnacing that, this issue was solved.

I used the state machine I made for the infantry units and similar to infantries I created a car manager system where it would spawn the cars from a pool.


### Results

Combining stationary infantry with mobile vehicle patrols created encounters with distinct pacing and decision-making.

Players were required to balance positioning, movement, and target prioritization instead of responding to a single enemy type.

This increased encounter variety while keeping AI complexity relatively low.

# Key Takeaways

---

Dust Devil reinforced the importance of player feel in action games.

Through this project, I learned that small details such as vehicle responsiveness, visual feedback, and movement effects can significantly impact player enjoyment (and the cat model because everyone was mentioning it).

Working within the game jam environment also improved my ability to prioritize features, communicate design decisions, and focus development effort on the elements that create the strongest player experience.