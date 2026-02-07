# Getting Started with Arda's Sculks

This guide will help you install and begin your adventure in the expanded sculk dimension.

---

## Installation

### System Requirements

**Minimum Requirements:**
- Minecraft Java Edition 1.21.1
- Java 17 or higher
- **<ins>4GB RAM</ins>** allocated to Minecraft
- NeoForge 21.1.65 or higher

**Recommended Requirements:**
- Minecraft Java Edition 1.21.1
- Java 21
- **<ins>6-8GB RAM</ins>** allocated
- Dedicated GPU for optimal performance

---

### Step-by-Step Installation

#### 1. Install NeoForge

1. Download **<ins>NeoForge 21.1.65+</ins>** for Minecraft 1.21.1
   - Visit: [neoforged.net](https://neoforged.net/)
   - Select version for Minecraft 1.21.1
   - Download the installer

2. Run the NeoForge installer
   - Choose "Install client"
   - Select your Minecraft directory
   - Click Install

3. Launch Minecraft
   - Open Minecraft Launcher
   - Select the **<ins>NeoForge profile</ins>**
   - Click Play to verify installation

#### 2. Install Dependencies

**<ins>Required: GeckoLib</ins>**
- Download GeckoLib for NeoForge 1.21.1
- Place in `.minecraft/mods` folder
- This is **required** for the mod to function

**Optional: JEI (Just Enough Items)**
- Recommended for viewing recipes
- Download JEI for NeoForge 1.21.1
- Place in `.minecraft/mods` folder

#### 3. Install Arda's Sculks

1. Download **<ins>Arda's Sculks 1.4.3.4.2</ins>**
   - From GitHub Releases
   - Or from CurseForge/Modrinth

2. Place the `.jar` file in `.minecraft/mods`

3. Launch Minecraft with NeoForge profile

#### 4. Verify Installation

1. Start Minecraft
2. Click "Mods" in main menu
3. Find "Arda's Sculks" in the list
4. Version should show: **<ins>1.4.3.4</ins>**

---

## First Steps

### Finding Sculk Content

#### Deep Dark Biome
- **<ins>Location</ins>**: Underground, Y: -64 to -16
- **Features**: Sculk patches, ancient cities
- **Dangers**: Wardens, darkness effect
- **Resources**: Sculk blocks, echo shards

#### Ancient Cities
- **<ins>Generation</ins>**: In Deep Dark biomes
- **Loot**: Sculk items, upgrade templates
- **Dangers**: Warden spawns, sculk sensors
- **Special**: Sculk Golem Spawners

#### Sculk Biomes (Dimension)
- **Sculk Plains**: Open grasslands with sculk vegetation
- **Sculk Deserts**: Sandy sculk wasteland
- **Wisterya Forest**: Dense sculk forest
- **Soul Sculk Plains**: Soul-infused variant
- **Radioactive Balsa Forest**: Radioactive sculk trees

---

### Early Game Progression

#### Phase 1: Basic Resources (First Hour)

**Goal**: Gather basic sculk materials

1. **Find Deep Dark**
   - Dig down to Y: -50 to -16
   - Look for sculk patches
   - Avoid triggering sensors

2. **Collect Materials**
   - Mine Sculk blocks (no special tool needed)
   - Break Sculk Sensors for components
   - Gather Echo Shards from cities
   - Collect Sculk Catalysts (requires **<ins>Silk Touch</ins>**)

3. **Craft Basic Tools**
   ```
   Sculk Planks Tools:
   - Sculk Planks Pickaxe (faster than wood)
   - Sculk Planks Axe
   - Sculk Planks Sword
   - Sculk Planks Hoe
   ```

#### Phase 2: Metal Age (2-3 Hours)

**Goal**: Obtain **<ins>Sculkerite materials</ins>**

1. **Find Sculkerite Ore**
   - Deep Granulite Sculkerite Ore
   - Found in deeper layers (Y: -50 to -64)
   - Mine with **<ins>Iron Pickaxe or better</ins>**

2. **Smelt Sculkerite**
   - Raw Sculkerite → Sculkerite Ingot
   - Use regular furnace or blast furnace
   - Collect Golden Sculk Pieces from mobs

3. **Craft Sculkerite Equipment**
   ```
   Sculkerite Tools (Better than Iron):
   - Sculkerite Pickaxe
   - Sculkerite Axe
   - Sculkerite Sword
   - Sculkerite Hoe
   - Sculkerite Paxel (Multi-tool)
   ```

4. **Create Sculkerite Armor**
   ```
   Full set provides:
   - High protection
   - Sculk resistance
   - Enhanced durability
   ```

#### Phase 3: Advanced Gear (5+ Hours)

**Goal**: Obtain endgame equipment

1. **Hunt Warden Creatures**
   - Kill Wardens for **<ins>Warden Bones</ins>**
   - Collect Golden Warden Claws
   - Gather Sculk Arms

2. **Upgrade to Warden Armor**
   - Use **<ins>Deep Dark Upgrade Template</ins>**
   - Requires Netherite base
   - Adds special abilities:
     - **<ins>Sonic Boom</ins>**: Sneak + Keybind
     - **<ins>Warden Feelings</ins>**: Sneak + Keybind

3. **Craft Legendary Items**
   - Golden Sculk Arms
   - Radioactive Sculk Arm
   - Sculkerite Long Sword
   - Sculk Bow with Sculk Arrows

---

### Essential Crafting Recipes

#### Sculk Planks
```
[Sculk Log] → 4x Sculk Planks
```

#### Sculk Planks Stick
```
[Sculk Planks]
[Sculk Planks]
→ 4x Sculk Planks Stick
```

#### Sculkerite Pickaxe
```
[Sculkerite Ingot] [Sculkerite Ingot] [Sculkerite Ingot]
        [  Stick  ]
        [  Stick  ]
```

#### Sculk Chest
```
[Sculk Planks] [Sculk Planks] [Sculk Planks]
[Sculk Planks] [           ] [Sculk Planks]
[Sculk Planks] [Sculk Planks] [Sculk Planks]
```

---

## Configuration

The mod includes configuration options to customize your experience.

### Configuration File Location
```
.minecraft/config/sculks_of_arda-common.toml
```

### Common Settings

```toml
[general]
    # Enable custom structure generation
    enableStructures = true
    
    # Boss spawn rate (0.0 - 1.0)
    bossSpawnRate = 0.05
    
    # Sculk spreading mechanics
    enableSculkSpreading = true
    
    # Radioactive effects
    radioactiveEffects = true

[gameplay]
    # Difficulty multiplier for mobs (0.5 - 2.0)
    difficultyMultiplier = 1.0
    
    # Loot drop rate multiplier (0.5 - 3.0)
    lootMultiplier = 1.0
    
    # Warden armor ability cooldown (seconds)
    wardenAbilityCooldown = 30
    
[performance]
    # Disable radioactive sensors if lagging
    disableRadioactiveSensors = false
    
    # Particle density (0.1 - 1.0)
    particleDensity = 1.0
```

---

## Tips for Beginners

### Survival Tips

1. **Bring Good Armor**
   - Deep Dark is dangerous
   - Sculk mobs deal heavy damage
   - Always have backup armor

2. **Light Sources**
   - Sculk areas are dark
   - Bring torches or lanterns
   - Some sculk blocks emit light

3. **Sound Management**
   - Sneak to avoid sensors
   - Don't run near shriekers
   - Wool blocks for quiet movement

4. **Healing Items**
   - Bring Golden Apples
   - Sculk Resin Apple (heals + effects)
   - Sweet Pale Cake
   - Creaking Cookie

### Combat Tips

1. **Fight Smart**
   - Study mob patterns
   - Use ranged weapons when possible
   - **<ins>Sculk Bow</ins>** is very effective

2. **Boss Preparation**
   - Full **<ins>Sculkerite armor</ins>** minimum
   - Bring totems of undying
   - Enchant all equipment
   - Potions of strength/regeneration

3. **Avoid Wardens**
   - Early game: Run away
   - Mid game: Distract with projectiles
   - Late game: Fight with **<ins>Warden Armor</ins>**

---

## Keybindings

The mod adds custom keybinds for special abilities:

| Keybind | Default | Function |
|---------|---------|----------|
| **<ins>Sonic Boom</ins>** | `Sneak + V` | Activate Sonic Boom attack (Warden Armor) |
| **<ins>Warden Feelings</ins>** | `Sneak + B` | Activate Warden Feelings ability |

### Changing Keybinds
1. Go to Options → Controls
2. Scroll to "Arda's Sculks" category
3. Click on keybind to change
4. Press desired key combination

---

## In-Game Guide Book

The mod includes an in-game guide book!

### Obtaining the Book
- **Recipe**: Craftable with book + sculk
- **Loot**: Found in Ancient Cities
- **Name**: "Arda's Sculks Book"

### Book Contents
- Item information
- Mob stats and hearts
- Crafting recipes
- Ore locations
- Village trades

---

## Troubleshooting

### Common Issues

**Mod Won't Load**
- Check Minecraft version (must be **<ins>1.21.1</ins>**)
- Verify NeoForge version (**<ins>21.1.65+</ins>**)
- Install **<ins>GeckoLib dependency</ins>**
- Check crash logs

**Missing Textures (Pink/Black)**
- Reinstall the mod
- Clear resource pack cache
- Verify mod file integrity

**Game Crashes**
- Allocate more RAM (**<ins>6GB recommended</ins>**)
- Update graphics drivers
- Check for conflicting mods
- Disable experimental features

**Lag/Performance Issues**
- Reduce particle density in config
- Disable radioactive sensors
- Lower render distance
- Close other applications

**Warden Abilities Not Working**
- Check keybinds are set
- Ensure wearing **<ins>full Warden Armor</ins>**
- Wait for cooldown to expire
- Try re-equipping armor

---

## Next Steps

Ready to dive deeper? Check out these pages:

- **[Blocks](03-Blocks.md)** - Learn about all blocks
- **[Items & Tools](04-Items-and-Tools.md)** - Discover all items
- **[Mobs](06-Mobs.md)** - Study enemy behaviors
- **[Bosses](07-Bosses.md)** - Prepare for boss fights
- **[Biomes](09-Biomes.md)** - Explore new biomes

---

## Pro Tips

1. **Always carry Wool** - Place it to avoid triggering sensors
2. **Mark Ancient Cities** - Use maps or coordinates
3. **Build Safe Bases** - Light up and reinforce
4. **Farm Sculk Catalysts** - Use for XP and sculk spreading
5. **Collect Everything** - Many items have hidden uses

---

<div align="center">

**Ready to begin your sculk adventure?**

Good luck, explorer!

</div>
