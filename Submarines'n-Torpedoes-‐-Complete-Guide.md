# Submarines'n Torpedoes

A Minecraft mod that adds fully functional submarines for underwater exploration and combat, featuring sonar detection, homing torpedoes, and underwater warfare systems.

## Overview

Pilot submarines that operate underwater. Submarines consume fuel to generate power for movement and abilities. Fire torpedoes to engage hostile entities and other submarines. Use sonar to detect nearby threats and terrain.

---

## Submarines

### Tactical Submarine

A single-seat underwater vehicle for exploration and combat.

### Player Protection

Passengers receive protective effects while riding:
- **Invulnerability**: Immunity to all damage (except submarine destruction)
- **Air Supply**: No oxygen draining

Protections are removed upon dismounting.

### Submarine Damage

Submarines only take damage from explosions. When health reaches zero, the submarine explodes and is destroyed along with its inventory.

---

## Controls

### Basic Movement

| Control | Default Key | Function |
|---------|-------------|----------|
| Forward | W | Move forward |
| Backward | S | Move backward |
| Turn Left | A | Rotate left |
| Turn Right | D | Rotate right |
| Ascend | Left Shift | Move upward |
| Descend | Left Ctrl | Move downward |

### Submarine Functions

| Control | Default Key | Function |
|---------|-------------|----------|
| Fire Torpedo | Left Mouse | Launch torpedo (2.0 power) |
| Sonar Toggle | Z | Enable/disable sonar |
| Sonar Ping | Y | Send sonar ping (2.0 power, 3s cooldown) |
| HUD Toggle | Tab | Switch between submarine/player HUD |
| Movement Mode | V | Cycle speed modes |
| Targeting Mode | B | Cycle targeting modes |
| Dismount | Left Alt | Exit submarine |

---

## Movement Modes

Three movement modes with different speed and power characteristics.

| Mode | Speed | Power Multiplier |
|------|-------|------------------|
| Silent | 3 blocks/sec | 1.0× (0.01/tick) |
| Cruise | 6 blocks/sec | 1.5× (0.015/tick) |
| Flank | 9 blocks/sec | 2.5× (0.025/tick) |

Cycle modes with V key. Each mode produces different motor sounds, affecting detectability in multiplayer.

---

## Power System

### Power Consumption

Power is consumed only when moving. Idle submarines use no power. Base consumption (0.01/tick) is multiplied by movement mode.

**Fixed Costs:**
- **Torpedo Launch**: 2.0 power
- **Sonar Ping**: 2.0 power

### Fuel System

Power regenerates automatically by consuming fuel from the submarine's inventory.

**Fuel Values:**

| Fuel Item | Power Restored | Usage Threshold |
|-----------|----------------|-----------------|
| Lava Bucket | 50.0 | ≤50% power |
| Coal Block | 30.0 | ≤70% power |
| Dried Kelp Block | 10.0 | ≤90% power |
| Blaze Rod | 5.0 | ≤95% power |
| Coal | 3.0 | ≤97% power |
| Charcoal | 3.0 | ≤97% power |
| Logs (any) | 1.5 | ≤100% power |
| Planks (any) | 1.0 | ≤100% power |
| Bamboo | 1.0 | ≤100% power |
| Stick | 0.5 | ≤100% power |

**Usage Thresholds:** Prevents fuel waste by consuming high-value fuels only when power is low. Lava buckets return empty buckets. All items not considered "fuel items" are not used (including torpedoes).

**Power Requirements:** Submarines cannot move at zero power. All controls are disabled until refueled.

---

## Torpedoes

### Lightweight Torpedo

Self-propelled homing projectile for underwater combat.

**Specifications:**
- **Speed**: 2.75 blocks/sec
- **Maximum Range**: 128 blocks
- **Explosion Power**: 4.0 (TNT equivalent)
- **Direct Hit Damage**: 50.0
- **Arming Delay (until it starts to track targets)**: 0.5 seconds

### Torpedo Behavior

**Lifecycle:**
1. **Launch**: Spawns ahead of submarine, begins moving
2. **Arming**: Travels straight for 10 ticks
3. **Target Acquisition**: Searches for valid targets
4. **Homing**: Adjusts course to intercept
5. **Detonation**: Explodes on impact, leaving water, or at max range

Torpedoes ignore the firing submarine. If a target becomes invalid, searches for new target.

### Self-Destruct Conditions

Torpedoes explode when:
- Colliding with blocks or entities
- Leaving water (after 5-tick grace period)
- Exceeding 128 blocks from firing position

---

## Targeting Modes

Determines which entities torpedoes will lock onto.

| Mode | Targets | Description |
|------|---------|-------------|
| All | Everything | Nearest entity regardless of type |
| Players | Players only | Player entities exclusively |
| Submarines | Submarines only | Other submarines exclusively |
| Entities | Mobs/entities | All entities except players and submarines |

Cycle modes with B key. Mode is set at launch and cannot change.

---

## Sonar System

Detects nearby entities and terrain underwater within a 64-block radius.

### Activation

1. **Enable sonar**: Z key
2. **Send ping**: Y key (costs 2.0 power, 3-second cooldown)

Z key enables/disables ping capability. Y key sends actual detection ping.

### Detection Specifications

**Range and Coverage:**
- **Maximum Range**: 64 blocks
- **Minimum Range**: 5 blocks (dead zone)
- **Coverage**: 360° horizontal, ±64 blocks vertical
- **Requirements**: Entities in water, solid underwater blocks

### Contact Types

| Type | Description |
|------|-------------|
| Submarine (red) | Other submarine entities |
| Player (purple) | Players in water |
| Small Entity (light-blue) | Fish and squid |
| Medium Entity (yellow) | Other mobs/entities |
| Item (white) | Dropped items |
| Terrain (light-green) | Solid underwater blocks |

### Display Mechanics

**Contact Lifecycle:**
- **Detection**: Created when ping sent
- **Hidden**: Invisible until sweep passes
- **Revealed**: Visible when swept
- **Fading**: Fades over 2 seconds
- **Removal**: Removed after fade

**Timing:**
- Unrevealed: Removed after 10 seconds
- Revealed: Removed 2 seconds after reveal
- Fade duration: 2 seconds

### Power and Cooldown

Each ping costs 2.0 power. Insufficient power displays error message. 3-second cooldown prevents spam. Cooldown attempts show remaining time.

### Ping Behavior

Successful ping:
1. Clears previous contacts
2. Scans 64-block radius for entities
3. Creates contacts for detections
4. Plays sound effect
5. Consumes 2.0 power
6. Starts 3-second cooldown

---

## Physics and Water Mechanics

### Water Requirements

Submarines operate only when submerged. Without water:
- Movement disabled
- Power consumption stops
- Controls unresponsive

Neutral buoyancy system with no gravity. Vertical movement controlled by Shift/Ctrl.

### Collision Behavior

Submarines automatically break lily pads. Bounding box uses max(width, length) for proper collision during rotation.

---

## Manufacturing System

### Manufacturing Table

Custom crafting station for submarines, torpedoes, and components. Right-click to open crafting interface.

![Manufacturing Table](https://cdn.modrinth.com/data/aptCgs4P/images/f53e2d8fc71afa1b7a2f1aa2e3cf3152e88db605.png)

### Crafting Recipes

**Tactical Submarine:**
- 1 Transducer
- 36 Steel Casing
- 1 Chest
- 1 Lava Bucket

**Lightweight Torpedo:**
- 1 Warhead
- 2 Steel Casing
- 2 Green Dye

**Components:**

*Transducer:*
- 9 Copper Ingot, 9 Amethyst Shard, 4 Iron Ingot

*Warhead:*
- 1 TNT, 2 Iron Ingot

*Steel Casing:*
- 3 Iron Ingot

*Submarine Repair Tool:*
- 4 Iron Ingot

### Recipe Categories

- **Submarines**: Complete vehicles
- **Weapons**: Torpedoes
- **Components**: Parts for recipes

---

## Repair System

Use Submarine Repair Tool to repair damaged submarines. Right-click to restore 10 health and consume 20 durability.

Full health submarines cannot be repaired (no durability consumed). Sound plays on successful repair.

---

## Limitations

**Submarines:**
- One passenger maximum
- Cannot operate above water
- Only damaged by explosions
- Cannot fire without power/during cooldown
- Sonar detects underwater only

**Torpedoes:**
- Self-destructs leaving water
- 128 block max range
- 10-tick arming delay

**Sonar:**
- Active pings only
- 5-block dead zone
- Water-only entity detection
- Water-only terrain detection
- 2-second contact fade
- Power cost and cooldown