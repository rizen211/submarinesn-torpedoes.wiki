The sonar system is the submarine's primary detection and navigation tool underwater. With a single key press, sonar sends out a ping that scans the surrounding area for entities and terrain, displaying contacts on a sweeping radar-like display.

## Overview

The sonar system works by sending out **active sonar pings** that scan the area and create contacts. There is no passive continuous detection - you must manually trigger pings to detect anything.

## Sonar Controls

| Control | Key | Function |
|---------|-----|----------|
| **Toggle Sonar** | Z (default) | Enable/disable the ability to use sonar (safety switch) |
| **Sonar Ping** | Y (default) | Send out an active sonar pulse to detect contacts |

**Requirements:**
- Must be in **Submarine HUD Mode** (press Tab if needed)
- Sonar must be **enabled with Z** before you can ping (acts as a safety switch)
- Each ping requires **2.0 power**
- Each ping has a **3-second cooldown**

## Detection Specifications

### Range and Coverage

| Parameter | Value |
|-----------|-------|
| **Maximum Range** | 64 blocks |
| **Minimum Range** | 5 blocks |
| **Coverage** | 360 degrees (full circle) |
| **Vertical Detection** | ±64 blocks from submarine |

### Detection Requirements

**Entity Detection:**
- Entities must be **in water** (submerged or touching water)
- Entities within 5 blocks are **not detected** (too close)
- Entities beyond 64 blocks are **not detected** (out of range)

**Terrain Detection:**
- Only detects **solid blocks** underwater
- Scans every **3 degrees** (120 rays total)
- Checks in **1-block increments** from 5 to 64 blocks
- Blocks must be **underwater** to appear on sonar

## Contact Types

The sonar system classifies detections into six categories:

| Contact Type | Description | Entities Included |
|-------------|-------------|-------------------|
| **Submarine** | Other submarines | All submarine entities |
| **Player** | Other players | Player entities in water |
| **Small Mob** | Small creatures | Fish (cod, salmon, tropical fish), squid |
| **Medium Entity** | Medium-sized entities | Other mobs and entities (not players/submarines) |
| **Item** | Dropped items | Item entities floating in water |
| **Terrain** | Underwater obstacles | Solid blocks underwater |

### Entity Classification

The system automatically classifies entities:
1. **Submarines** are identified first
2. **Players** are identified second
3. **Items** are identified third
4. **Small mobs** are identified by name (squid, cod, salmon, tropical)
5. Everything else is classified as **Medium Entity**

## Sonar Display

### Sweep Mechanics

The sonar uses a rotating sweep line to reveal contacts:

- **Sweep Speed**: 1.5 degrees per tick (30 degrees per second)
- **Full Rotation**: 12 seconds per complete sweep
- Contacts are **hidden** until the sweep line passes over them
- Once revealed, contacts **fade out** over 2 seconds

### Contact Visibility

**Contact Lifecycle:**
1. **Detection**: Contact is created when ping is sent
2. **Hidden**: Contact exists but is invisible until swept
3. **Revealed**: Contact becomes visible when sweep line passes over it (±3.5 degree tolerance)
4. **Fading**: Contact fades out over 2 seconds after reveal
5. **Removed**: Contact is removed after fading completes

**Timing:**
- **Unrevealed contacts**: Removed after 10 seconds if never revealed
- **Revealed contacts**: Removed 2 seconds after being revealed
- **Fade duration**: 2 seconds from full opacity to invisible

### Visual Feedback

- Contacts appear on the sonar display at their relative position
- Different contact types may have different visual representations
- The sweep line rotates continuously when sonar is active
- Contacts fade with decreasing alpha over their 2-second lifetime

## Active Sonar Ping

### Usage

1. Enable sonar with **Z** key
2. Press **Y** to send a ping
3. System scans for all entities and terrain within range
4. Contacts appear on sonar display
5. Sweep line reveals contacts as it rotates

### Power Consumption

- **Cost**: 2.0 power per ping
- If power is below 2.0, ping fails with an "insufficient power" message
- Power is consumed when the ping is sent

### Cooldown System

- **Cooldown Duration**: 3 seconds (3000 milliseconds)
- Attempting to ping during cooldown shows remaining time
- Cooldown message displays seconds rounded up (e.g., "2 seconds remaining")
- Cooldown starts when ping is successfully sent

### Ping Behavior

When a ping is sent:
1. **Clears all existing contacts** from previous pings
2. **Scans for entities** in a 64-block cube centered on submarine
3. **Scans for terrain** in 120 radial directions
4. **Creates contacts** for all valid detections
5. **Plays sonar ping sound** effect
6. **Consumes 2.0 power**
7. **Starts 3-second cooldown**

## Detection Details

### Entity Detection Process

For each entity within the 64-block search area:
1. Calculate distance from submarine
2. Check if distance is between 5 and 64 blocks
3. Verify entity is in water
4. Calculate relative angle from submarine's heading
5. Classify entity type
6. Create sonar contact with position, type, distance, and angle

### Terrain Detection Process

For each of 120 directions (every 3 degrees):
1. Cast ray from submarine in that direction
2. Check every block from 5 to 64 blocks distance
3. Find first solid block underwater
4. Create terrain contact at that position
5. Stop checking further in that direction

### Coordinate System

- **Angle**: Relative to submarine's heading (0° = straight ahead)
- **Distance**: 3D distance from submarine position
- **Position**: Stored as relative vector from submarine

## Technical Details

### Sonar System Parameters

```
Maximum Range: 64.0 blocks
Minimum Range: 5.0 blocks
Sweep Speed: 1.5°/tick (30°/second)
Terrain Scan Angle Increment: 3°
Terrain Scan Distance Increment: 1 block
Contact Fade Duration: 2000ms
Unrevealed Contact Timeout: 10000ms
Sweep Reveal Tolerance: ±3.5°
```

### Performance Characteristics

**Entity Scan:**
- Searches all entities in a 128×128×128 block volume
- Filters by distance, water status, and proximity
- Runs once per ping activation

**Terrain Scan:**
- 120 rays (every 3 degrees)
- Up to 60 block checks per ray
- Maximum 7,200 block checks per ping
- Stops at first solid block per ray

### Update Cycle

Every tick:
1. Increment sweep angle by 1.5°
2. Wrap sweep angle at 360°
3. Remove expired contacts
4. Check if sweep passes over unrevealed contacts
5. Reveal contacts when sweep angle matches

## Sonar Limitations

### What Sonar Cannot Detect

- Entities **above water surface**
- Entities **within 5 blocks** (dead zone)
- Entities **beyond 64 blocks**
- **Non-solid blocks** (water, plants, etc.)
- Blocks **above water**

### Environmental Factors

- Sonar works **only underwater**
- Requires submarine to be **in water**
- Terrain detection limited to **solid blocks**
- No distinction between block types (all shown as terrain)

## Usage Notes

- Sonar ping clears previous contacts, so timing matters
- The sweep reveals contacts gradually, not instantly
- Contacts near the submarine (< 5 blocks) won't appear
- Multiple pings before sweep completes will reset contacts
- Power consumption can be significant during extended use (2.0 per ping, 3-second cooldown)
- Combining with visual observation is recommended for close-range navigation