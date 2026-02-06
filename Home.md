# Arda's Sculks: Official Technical Documentation and Encyclopedia

## 1. Project Overview
Arda's Sculks is a comprehensive expansion for the Deep Dark ecosystem. It introduces a high-tier progression system beyond Netherite, a new dimension (The Ancient World), and complex entity AI with skeletal animations powered by Geckolib. This documentation covers all gameplay mechanics, technical entity data, and material sciences.

---

## 2. Dependencies and Installation
### 2.1 Core Requirements
* **Geckolib Integration:** Versions 1.4 and above require the Geckolib animation engine. This is critical for the jointed, humanoid animations of bosses like the Shadow Hunter.
* **Mod Loader:** Forge / NeoForge.
* **Hardware Note:** Due to advanced entity AI and biome density, 4GB of allocated RAM to Minecraft is recommended for optimal performance in the Ancient World.

### 2.2 Versioning Notes
* **Build 1.21.1:** The primary development branch. Feature-complete.
* **Build 1.20.1:** A legacy backport. Does not feature structure loot in certain biomes and contains unpatched entity pathfinding bugs.

---

## 3. The Ancient World Dimension
The Ancient World is a dark-matter dimension accessed via the Ancient City.

### 3.1 Portal Mechanics
* **Portal Frame:** Found naturally in Ancient City structures.
* **Activation:** Requires the Ancient World Portal Igniter.
* **Internal ID:** ardas_sculks:ancient_world
* **Atmospheric Data:** Permanent darkness fog. Light sources have a 15% reduced effective radius.

---

## 4. Boss Bestiary: Advanced Combat Data

### 4.1 Shadow Hunter (Humanoid Boss)
The Shadow Hunter is a high-mobility, humanoid boss utilizing advanced jointed animations.
* **Health:** 450 HP (225 Hearts)
* **Primary Weapon:** Shadow Blade
* **Abilities and Mechanics:**
    * **Teleportation:** Periodically teleports behind the player to bypass shields.
    * **Sword Combo:** High-speed sword swings with a 0.5s cooldown.
    * **Kick Attack:** A physical kick animation that deals high knockback and stuns the player for 1 second.
    * **Agility:** Movement speed is 1.5x faster than a standard player.
* **Loot:** Rare shadow-tier materials and high experience yield.

### 4.2 Sculk Golem (The Guardian)
A massive, heavy-hitting tank found in specialized arenas.
* **Health:** 300 HP (150 Hearts)
* **Attack Damage:** 18 Points
* **Armor:** 12 Points
* **Abilities:**
    * **Ground Slam:** Hits the ground to create a 5-block radius AOE (Area of Effect) damage.
    * **Summoner:** Periodically summons smaller sculk entities to distract the player.
    * **Loot:** Sculk Crystal (Core component for the Multi-Tool).

### 4.3 Radioactive Warden (Toxic Variant)
An apex predator enhanced by radioactive sculk matter.
* **Health:** 600 HP (300 Hearts)
* **Attack Damage:** 35 Points
* **Abilities:**
    * **Creaking Reinforcements:** Summons exactly 2 Creaking minions to defend its position.
    * **Sonic Boom:** A ranged sound-wave attack that bypasses armor.
    * **Ground Slam:** Heavy melee impact causing high structural knockback.
    * **Toxic Aura:** Applies Poison and Darkness effects to all players within a 10-block radius.

---

## 5. Hostile Entities (Standard Units)

| Entity | HP | Damage | Special Traits |
| :--- | :--- | :--- | :--- |
| Sculk Ghost | 60 | 8 | Flying, dashing melee AI. |
| Sculk Creeper | 25 | 25 | Explodes into Slowness II and Darkness. |
| Sculk Skeleton | 25 | 5 | Uses Knockback II arrows. |
| Sculk Creaking | 40 | 10 | High physical damage resistance. |
| Agile Slime | 16 | 6 | Extremely high movement speed; split mechanic. |

---

## 6. Material Science: Sculkerite and Tools

### 6.1 Sculkerite Specifications
Sculkerite is a post-Netherite material. All items are immune to fire and lava.

* **Sculkerite Sword:** 9 Damage | 1.6 Speed | 2500 Durability
* **Sculkerite Pickaxe:** 7 Damage | 1.2 Speed | 12.0 Mining Speed
* **Sculkerite Axe:** 11 Damage | 1.0 Speed | 12.0 Mining Speed
* **Sculkerite Multi-Tool:** 10 Damage | 1.2 Speed | 14.0 Mining Speed | 3500 Durability
* **Sculk Arms:** 12 Damage | 1.4 Speed | Warden-tier knockback.

---

## 7. Advanced Furnace Mechanics
The Advanced Furnace is the only machine capable of processing Sculkerite.

### 7.1 Input Configuration
1. **Slot 1:** Molten Iron Bucket (Acts as a binding agent).
2. **Slot 2:** Molten Sculk Bucket (Acts as the catalyst).
3. **Slot 3:** Base Netherite Item.
4. **Fuel:** Solid fuel or Lava.

### 7.2 Transmutation Data
* **Cook Time:** 300 Ticks (15 Seconds).
* **Efficiency:** Returns 2 empty buckets upon completion.
* **Note:** Transformation will fail if catalysts are not in the correct order.

---

## 8. Biome Exploration Data

* **Soul Sculk Plains:** Walking speed reduced by 40%. Dense soul sensor placement.
* **Black Birch Forest:** Primary spawning ground for Creaking. Features unique Black Birch wood.
* **Wisterya Forest:** Rock-heavy biome with colorful flora and high verticality.
* **Sculk Deserts:** Barren lands containing Return Portals (used to exit the dimension).
* **Radioactive Balsa Forest:** Toxic atmosphere; contains Radioactive Balsa wood sets.

---

## 9. Wood and Construction
The mod adds four complete wood sets (Planks, Doors, Slabs, Stairs, Fences, Trapdoors):
1. **Sculk Wood Set**
2. **Black Birch Wood Set**
3. **Wisterya Wood Set**
4. **Radioactive Balsa Wood Set**

---

## 10. Localization and Development
### 10.1 Language Support
* **English (US/UK):** Full Support.
* **Turkish (TR):** Native support (Translated by Arda Ayd).
* **Portuguese (BR):** Community support (Translated by Iago Emanuel).

### 10.2 Modpacks and Source Code
* **Permissions:** Users are authorized to use this mod in any modpack.
* **Contributions:** The source code is public for integration and bridge-mod development.

---
*Wiki Page Version: 1.4.3.3-Technical*
*Maintained by IxraPlayer*