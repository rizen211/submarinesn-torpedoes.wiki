Targeting modes control what types of entities your torpedoes will lock onto and track.

## The Four Modes

| Mode | Targets | Description |
|------|---------|-------------|
| **All** | Everything | Torpedoes track whatever entity is closest |
| **Players** | Players only | Only locks onto player entities |
| **Submarines** | Submarines only | Only targets other submarines |
| **Entities** | Mobs and entities | Targets mobs but ignores players and submarines |

## Switching Modes

- **Keybind:** Press **B** to cycle through modes (default)
- **Cycle Order:** All → Players → Submarines → Entities → All
- A message displays confirming the new mode
- Mode changes are instant

## How Targeting Works

- Torpedoes have a **10-tick arming delay** after firing before they can acquire targets
- Once armed, the torpedo searches for the nearest valid target based on the current mode
- The torpedo will **not target the submarine that fired it**
- If a target becomes invalid (dies, moves out of range, wrong type), the torpedo searches for a new target
- Torpedoes continuously home in on their target until impact

## Technical Details

- Targeting mode is set when the torpedo is fired
- The mode determines which entities are considered valid targets
- Torpedoes acquire targets automatically after the arming delay
- Target selection is based on proximity to the torpedo