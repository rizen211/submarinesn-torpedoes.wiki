This page explains how the submarine power system works, including power consumption rates, fuel values, and power management strategies.

## Overview

Submarines run on an internal power system with a maximum capacity of **100.0 power units**. Power is consumed during movement and when using certain features. The submarine automatically burns fuel items from its inventory to regenerate power.

## Power Consumption

### Movement Power Consumption

Power is **only consumed when the submarine is moving**. Idle submarines do not consume power.

The base power consumption rate is **0.01 power per tick**, but this is multiplied by your current movement mode:

| Movement Mode | Power Multiplier | Power per Tick | Power per Second |
|---------------|------------------|----------------|------------------|
| **Silent** | 1.0x | 0.01 | 0.2 |
| **Cruise** | 1.5x | 0.015 | 0.3 |
| **Flank** | 2.5x | 0.025 | 0.5 |

**Note:** These times assume continuous movement without refueling.

### Action Power Costs

Certain submarine actions consume fixed amounts of power:

| Action | Power Cost | Notes |
|--------|------------|-------|
| **Fire Torpedo** | 2.0 | Refunded if no torpedo available |
| **Sonar Ping** | 2.0 | Also has 3-second cooldown |

### Movement Without Power

If your submarine runs out of power:
- The submarine **cannot move** even if you press movement keys
- All controls are disabled until power is restored
- The submarine will stop moving and remain stationary
- Fuel will automatically be consumed if available in inventory

## Fuel System

### Fuel Values

Different fuel items provide different amounts of power when consumed:

| Fuel Item | Power Restored | Usage Threshold | Efficiency Notes |
|-----------|----------------|-----------------|------------------|
| **Lava Bucket** | 50.0 | ≤50% power | Best fuel, returns empty bucket |
| **Coal Block** | 30.0 | ≤70% power | Excellent efficiency |
| **Dried Kelp Block** | 10.0 | ≤90% power | Good for topping off |
| **Blaze Rod** | 5.0 | ≤95% power | Compact and efficient |
| **Coal** | 3.0 | ≤97% power | Standard fuel |
| **Charcoal** | 3.0 | ≤97% power | Same as coal |
| **Logs** (any type) | 1.5 | ≤100% power | Emergency fuel |
| **Planks** (any type) | 1.0 | ≤100% power | Low efficiency |
| **Bamboo** | 1.0 | ≤100% power | Renewable but weak |
| **Stick** | 0.5 | ≤100% power | Very inefficient |

### Automatic Fuel Consumption

The submarine automatically consumes fuel from its inventory when:
- Current power is below maximum capacity
- A valid fuel item is found in the inventory
- The fuel wouldn't be wasted (based on usage threshold)

### Usage Thresholds Explained

To prevent wasting fuel, the submarine uses a smart fuel consumption system:

- **High-value fuels** (like lava buckets) are only used when power is low enough that most of their energy won't be wasted
- **Low-value fuels** (like sticks) are used more liberally to top off the tank

**Example:**
- A **coal block** (30.0 power) will only be consumed if your power is at **70% or less** (≤70.0 power)
- This ensures you get at least 30.0 power worth of benefit
- A **stick** (0.5 power) will be consumed at any level since it provides so little power

### Special Fuel Mechanics

**Lava Buckets:**
- Provide the most power (50.0)
- After consumption, the **empty bucket is returned** to your inventory
- Only used when power is at 50% or below
- The empty bucket is placed in the first available slot

**Torpedoes:**
- Torpedoes in your inventory are **never used as fuel**
- The system automatically skips them when searching for fuel items

## Power Monitoring

### Visual Indicators

The submarine HUD displays:
- **Current power level**: Shown as a number

### Power Warnings

The submarine will:
- **Stop moving** when power reaches 0
- Automatically consume fuel to restore power
- Show "insufficient power" messages when trying to use sonar without enough power

## Technical Details

**Power System Characteristics:**
- Maximum capacity: 100.0 power units
- Minimum capacity: 0.0 power units
- Power cannot exceed maximum (excess is wasted)
- Power cannot go below zero
- Fuel consumption happens automatically every tick
- Only one fuel item consumed per refuel cycle

**Tick Information:**
- Minecraft runs at 20 ticks per second
- Movement power is consumed per tick (20 times per second)
- Example: 0.01 power/tick = 0.2 power/second in Silent mode

## Summary

**Key Takeaways:**
- Power is consumed **only when moving** (idle submarines use no power)
- Movement mode significantly affects consumption (1.0x to 2.5x multiplier)
- Torpedoes and sonar each cost 2.0 power per use
- Lava buckets are the best fuel (50.0 power, returns bucket)
- Fuel is consumed automatically and intelligently to minimize waste
- Plan your fuel loadout based on journey length and expected combat

**Power Conservation:**
- Use Silent mode for maximum efficiency
- Avoid unnecessary movement
- Plan sonar ping usage (2.0 power + 3-second cooldown)
- Keep fuel reserves for emergencies