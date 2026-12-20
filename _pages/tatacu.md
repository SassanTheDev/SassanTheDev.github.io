---
title: "The Ancient Tome: A Chronicle Unwritten"
permalink: /personal-projects/tatacu
author_profile: true
---

# Overview

<ul>
  <li><b>Genre:</b> RPG, Text-based, Turn-based combat, Pixel graphics</li>
  <li><b>Team size:</b> 1 (solo developed)</li>
  <li><b>Timeline:</b> 3 months (hobby project, from version 0.1.0 to 0.11.0)</li>
  <li><b>Released:</b> September 2026 (first release)</li>
  <li><b>Platforms:</b> Web browser</li>
  <li><b>My role:</b> Game programmer, Game designer, Pixel artist</li>
  <li><b>Tools:</b> Godot 4, Trello, Google Suite, Microsoft Office, Aseprite, Ableton Live</li>
</ul>

**Play:** [Browser](https://immersance.itch.io/tatacu)

**Description:** The Ancient Tome: A Chronicle Unwritten is a text-based RPG inspired by traditional tabletop role-playing games. Players create their own custom character, explore a world through branching scenarios, make decisions using their attributes, collect equipment, and engage in turn-based combat. The game features a character progression system, equipment management, and a variety of abilities that influence combat encounters.

The project started with a small initial release (0.1.0) in September 2026. Over the following three months, I developed and introduced additional gameplay systems through successive updates, eventually reaching version 0.11.0 as of the time I'm writing this case study.

<video width="640" height="360" controls>
  <source src="/images/tatacu-trailer.mp4" type="video/mp4">
</video>


# Responsibilities

As the sole developer, I was responsible for the entire project including:

* Skill tree and character progression system.
* Character page and equipment system.
* Inventory and item management system.
* Turn-based combat system.
* Ability and status effect system.
* Character creation system.
* Scenario management system.
* save/loading system.

# Skill Tree System

### Goals

I wanted to create a character progression system inspired by D&D and with plans to add weapon specific skill tree similar to RPGs such as Skyrim and Albion Online.

Rather than relying on a traditional leveling system, I wanted individual attributes to progress independently. This would allow players to develop specific part of their characters according to their preferred playstyle while creating diversity and uniqueness for each run.

The system tracks six primary attributes similar to D&D:

* Strength
* Dexterity
* Constitution
* Intelligence
* Wisdom
* Charisma

### Root cause analysis

One of the main design considerations was creating a system where every character could follow a unique progression path. I wanted attributes and weapon proficiency to have their own progression paths, allowing players to specialize in particular areas.

A traditional system would make progression relatively straightforward, but it would also limit how independently players could develop their characters.

Another consideration was how progression would interact with the rest of the game. Increasing an attribute should have a meaningful effect on the character's abilities rather than being limited to some dialogue options.

### Solutions

I implemented a resource based character data structure (`CharData`) to store primary attributes, secondary attributes, and equipment mastery levels.

Progression data is stored separately through an `XPData` resource, keeping experience values independent from the character's main statistics because only the player uses them while every NPC uses a (`CharData`).

I also established a progression structure for weapon mastery, with separate values for different weapon categories.

The intention was to expand this into a more detailed progression system where players could improve their proficiency with individual weapon types.

### Results

The resulting architecture provides a foundation for independent character and weapon progression.

The current implementation establishes the attribute and weapon mastery progression framework, while automatic experience rewards from dialogue and combat remain planned for a future iteration.

# Character Page System

### Goals

The character page was designed to provide players with a centralized overview of their character's equipment and attributes.

I took inspiration from the equipment interface in World of Warcraft, where players can manage individual equipment slots and immediately see how their equipment affects their character.

<p align="center">
  <img src="/images/character-panel-wow.png" alt="WoW character panel" />
</p>
<p align="center">
  <img src="/images/tatacu-character-panel.png" alt="tatacu character panel" />
</p>


The equipment system includes 11 slots covering armor, accessories, and weapons.

### Root cause analysis

The main challenge was managing weapon equipment since the player's abilities depend on the main hand weapon.

Equipment could modify both primary and secondary attributes as well, meaning that equipping or removing an item required recalculating the character's statistics.

The game supports one-handed and two-handed weapons, and when you're not equipped with any weapons, it will fill the slot with unarmed (which is a weapon type). Equipping a two-handed weapon requires both hand slots, while removing it should restore the unarmed configuration.

This meant equipment changes could affect not only character attributes but also the abilities available during combat.

### Solutions

I implemented a centralized equipment management system using `PageData`, a custom Resource responsible for storing the equipment assigned to each slot.

Each equipment item contains its own attribute modifiers, allowing the character page to calculate equipment bonuses dynamically.

When an item is equipped, the system checks its equipment type and determines the appropriate slot.

For equipment that supports multiple slots, such as shoulders, arms, and feet, the system automatically selects an available slot. If both slots are occupied, the previously equipped item is returned to the inventory.

Weapon management required additional handling:

* One-handed weapons occupy one hand slot.
* Two-handed weapons occupy both hand slots.
* Equipping a two-handed weapon automatically unequips the existing weapons.
* Removing a weapon restores the unarmed equipment where necessary.

I also separated secondary attribute calculations into a dedicated `SecAtt` class with static functions.

This class calculates values such as maximum health, stamina, sanity, damage, and other derived statistics using the character's primary attributes and equipment bonuses.

By centralizing these calculations, other systems can retrieve the correct values without duplicating the underlying formulas.

### Results

The final system allows players to freely manage their equipment while keeping character attributes synchronized.

Equipment changes are reflected immediately, and weapon configurations correctly interact with the combat system.

Separating equipment data from character statistics also made it easier to introduce new equipment without rewriting the underlying character page logic.

# Inventory System

### Goals

I wanted to create an inventory system inspired by The elder scrolls: Skyrim.

The inventory needed to support more than simply storing items. It had to interact with equipment, shops, quest rewards, and loot while maintaining consistent item quantities and weight limits.

The main objectives were:

* Item stacking and quantity management.
* Weight-based inventory limits.
* Equipment integration.
* Support for multiple inventory types.
* Buying and selling items.
* Handling quest rewards when the inventory is full.

### Root cause analysis

The biggest challenge was managing item transfers between different inventories and the character page.

Items could move between the player's inventory, NPC inventories, loot inventories, and equipment slots.

Without careful management, these interactions could lead to duplicated items, incorrect quantities, or inconsistencies between the inventory data and its visual representation.

Another challenge was keeping the system modular.

As more functionality was introduced, the original implementation became increasingly difficult to maintain. I found myself adding more code to handle individual interactions rather than extending a reusable system.

This made the inventory system unnecessarily complicated.

### Solutions

I redesigned the inventory around custom Godot Resources.

Each item inherits from a common `ItemData` resource, allowing different item categories to share a consistent data structure while maintaining their own properties.

For example, equipment, consumables, materials, and tools have their own specialized data definitions.

The actual inventory contents are stored separately through `InventoryData`, which maintains a dictionary containing item references and their quantities.

This separation allows the same inventory logic to work with different item types without requiring separate implementations.

I also implemented several interactions:

* Items can be stacked and their quantities updated.
* Equipment can be equipped directly from the inventory.
* Consumables can restore character resources.
* Items can be dropped.
* Items can be transferred between different inventories.
* The inventory weight limit is calculated using the character's strength and equipment bonuses (the higher the character's strength is, more weight they can carry).

One additional feature was handling quest rewards when the player has insufficient inventory capacity.

The game opens a loot inventory where players can choose to either remove existing items to make room for it or discard the reward.

I also implemented a shop scene that can appear randomly, allowing players to buy and sell items which was easy thanks to the new design.

### Results

The final inventory system supports multiple item categories and different inventory types and interactions through a shared implementation.

Refactoring reduced unnecessary code and made the system easier to maintain and extend.

More importantly, inventory management became connected to the rest of the gameplay systems rather than functioning as an isolated feature.

Equipment, quest rewards, shops, and loot all use the same underlying item management structure.

# Turn-Based Combat System

### Goals

Combat was one of the most challenging systems in the entire project.

I wanted to create a turn-based combat system inspired by tabletop RPG mechanics, particularly the use of dice rolls to determine initiative and resolve combat decisions.

The goal was to create a system that was flexible enough to support different combat abilities, enemies, and status effects without requiring separate combat implementations.

The main objectives were:

* Initiative-based turn ordering.
* Round-based combat.
* Shared combat functionality between players and enemies.
* Ability-based combat interactions.
* Status effects and cooldown management.
* Dynamic target selection.
* Support for different combat outcomes.

### Root cause analysis

The biggest challenge was managing the combat turn sequence.

Unlike a simple turn-based system where the player and enemy alternate turns, this implementation uses initiative rolls to determine the order of every combatant.

At the beginning of combat, each participant receives an initiative roll using a D20. The results are then sorted to establish the turn order.

However, this introduced additional complexity when combatants were removed from the sequence.

One particularly difficult bug occurred when an enemy died during combat. Removing that enemy from the turn-order array could shift the indices of the remaining combatants.

As a result, the turn manager could incorrectly advance the turn and skip the next combatant.

Another challenge was ensuring that status effects, cooldowns, and other combat-related values were updated at the correct point in the turn sequence.

### Solutions

I implemented a centralized combat manager responsible for controlling the combat lifecycle and turn order.

At the beginning of combat, the system gathers all combatants, rolls initiative, and sorts them into descending order.

Each combatant then takes its turn according to the resulting sequence.

Rather than implementing separate combat systems for players and enemies, I designed both to use the same ability data structure.

This allowed enemies and players to interact with the same underlying ability framework.

The combat manager delegates tasks to other systems that:

* Determining initiative and turn order.
* Tracking the current combatant.
* Managing combat rounds.
* Processing status effects.
* Advancing ability cooldowns.
* Handling combatant removal.
* Determining victory and defeat conditions.

To address the turn-order issue, I implemented additional index management when a combatant is removed.

The manager records the removed combatant's position and adjusts the current turn index depending on whether the removed combatant was before or after the active participant.

This prevents the turn sequence from incorrectly advancing past the next combatant.

Buffs, defensive effects, and stuns are processed as combatants begin their turns, with durations updated according to the combat round and initiative order.

Another important feature was making the enemy AI use the same ability framework as the player.

Enemies evaluate their available abilities, checking cooldowns and available stamina before selecting an action. Their decisions also account for their current health, allowing them to use defensive or healing abilities when appropriate.

### Results

* The final combat system supports multiple combatants, initiative-based turn ordering, reusable abilities, and several types of status effects.
* Using a centralized turn manager made it easier to control combat progression and handle situations where combatants are removed during a round.
* Sharing the ability framework between players and enemies also reduced the need for separate implementations and made combat content easier to expand.
* Although combat required significant debugging and iteration, it became the foundation for the game's encounters and enemy interactions.

# Ability System

### Goals

I wanted a modular ability system that would allow me to create, configure, and balance abilities without having to implement every individual ability separately.

Since abilities are one of the main components of combat, I wanted their behavior to be reusable and their properties configurable through Godot's Inspector.

The main objectives were:

* Reusable ability definitions.
* Configurable stamina costs and cooldowns.
* Different ability behaviors.
* Support for multiple targets.
* Usable with both player and enemy combatants.

### Root cause analysis

A straightforward approach would have been to implement each ability individually inside the combat system, however this would quickly become difficult to maintain as more abilities were introduced.

Each new ability would require additional conditions and logic inside the combat manager, making the system increasingly dependent on individual ability implementations.

I wanted to avoid this and keep the combat manager responsible for controlling combat rather than defining how every ability works.

### Solutions

I designed the ability system around custom Godot Resources.

All abilities inherit from a common `AbilityData` resource, which contains shared properties such as:

* Ability name and description.
* Icon.
* Stamina cost.
* Cooldown.
* Target count.

Different ability categories inherit from this base resource and implement their own behavior.

For example:

* `DamageData` handles damage-based abilities.
* `BuffData` handles temporary buffs and regeneration.
* `DefenseData` handles defensive effects.
* `StunData` handles abilities that prevent enemies from acting.

This structure allows individual abilities to be created and configured directly through the Inspector using `.tres` resources.

I implemented several abilities to test the system:

**Basic Attack:** Deals basic damage to a single target and restores some stamina.

**Power Attack:** Deals significantly higher damage to a single target at the cost of stamina.

**Cleave:** Deals lower damage to multiple enemies simultaneously.

**Stun:** Prevents a selected target from acting for a number of turns.

**Healing Buff:** Restores health over multiple turns.

Each ability can have its own stamina cost, cooldown, and other configurable properties.

The combat manager interacts with these resources through their shared base structure, while the individual ability classes handle their specific effects.

### Results

The final ability system allows new abilities to be created and balanced primarily through custom Resources rather than additional combat manager logic.

This reduced coupling between combat management and individual ability behavior.

It also made it easier to experiment with different abilities and adjust their balance without repeatedly modifying the underlying combat implementation.

Adding and removing abilities from a weapon became as easy as drag and drop.

# Character Creator System

### Goals

The character creator was designed to give players control over their character before starting the game.

I wanted players to configure their character's identity, distribute attribute points, and select their starting equipment.

The main objectives were:

* Character identity customization for narrative purposes.
* Attribute point allocation.
* Starting equipment selection.

### Root cause analysis

The main challenge was ensuring that character creation produced valid data for the systems that depended on it.

The information entered by the player had to be transferred into the character data structure, initialized correctly, and made available to the inventory, character panel, and combat systems.

### Solutions

I divided the character creator into three main sections:

**Character Information**

Players can configure their character's name, age, gender, and origin.

These options currently serve as narrative customization rather than affecting gameplay statistics.

**Attributes**

Players receive a fixed number of attribute points (10 currently) to distribute between the six primary attributes.

**Starting equipment**

Players can select their starting armor and weapon.

Once character creation is complete, the system initializes the player's data and transitions into the main gameplay environment.

### Results

The character creator provides a starting point for player progression and allows players to begin the game with a unique characters each run.

# Scene Management System

### Goals

Since the game is primarily driven by text-based scenarios, scene management became an important part of the overall architecture.

I wanted to create a system where the game could progress through different scenarios and branching dialogue without requiring a separate scene or custom implementation for every interaction.

The main objectives were:

* Data-driven scenario management.
* Support for branching dialogue and player choices.
* Different types of dialogue options (combat and conditional that requires a D20 roll).
* Roguelike progression and random encounters.

### Root cause analysis

The main challenge was managing the relationship between the game's active environment, roguelike progression, and persistent player data.

Unlike a conventional level-based game, the player spends most of their time progressing through different scenarios.

Each scenario (story) consists of states. Each state can contain descriptions, images, and multiple options. Depending on the player's decision, the game may transition to another state, initiate combat, open a shop, or trigger a different interaction.

Managing all these transitions through individual scene implementations would have introduced unnecessary complexity.

Another major challenge was saving and loading the current scenario.

The game needed to preserve the player's progress after dialogue choices, including the active scenario, current state, and scenario progression counter.

During development, I encountered an issue where loading a saved game from the main menu could cause newly initialized scene data to overwrite the loaded data.

This was particularly difficult because the problem was related to how the different scenes were initialized and how data was transferred between them.

### Solutions

I implemented a system responsible for managing the active gameplay environment.

Instead of replacing the entire game scene every time the player transitions between environments, the system instantiates and removes environments under a dedicated environment node.

This allows persistent game objects, such as the player and other core systems, to remain available while the active environment changes.

For scenario management, I created a data-driven structure using custom Resources.

Each scenario contains multiple states, and each state can contain:

* A description.
* An optional image.
* Multiple dialogue options.
* Conditional requirements.

I also implemented different option types to support different interactions.

Normal options allow the player to progress through dialogue, while conditional options use attribute checks and dice rolls to determine the outcome. Combat options connect the scenario system to the combat manager, allowing encounters to begin directly from dialogue choices.

The scenario manager is responsible for loading the active scenario, tracking visited states, and generating the available dialogue options.

### Results

The final scene management architecture allows the game to progress through different environments and branching scenarios without requiring individual scene implementations for every dialogue interaction.

Using custom Resources for scenario data also separates narrative content from the code responsible for processing it, allowing non-coders to be able to add their scenarios to the game easily.

The project also established a centralized approach to saving and loading gameplay data.

# Key Takeaways

The Ancient Tome: A Chronicle Unwritten was one of my most challenging personal projects, particularly because I developed it entirely on my own and implemented many complex systems that interacted with each other at the same time.

Working on the project gave me the opportunity to build several interconnected gameplay systems rather than focusing on a single mechanic.

One of the biggest lessons was the importance of designing systems around their relationships with one another. The inventory, character panel, character creator page, and combat systems all depend on shared data, so changes in one system can affect several others.

I also learned the importance of iteration. The inventory system went through multiple refactors, and the combat system required considerable debugging before its turn management worked as intended.

Another important lesson was separating data from behavior. Using custom Resources for items, abilities, characters, and scenarios made it easier to introduce new content without continuously expanding the core gameplay code.

Finally, developing the project through successive releases taught me to prioritize functionality, build systems incrementally, and improve existing implementations as the project grew.

Overall, this project strengthened my understanding of gameplay programming, system architecture, and the challenges involved in building interconnected RPG mechanics from the ground up.