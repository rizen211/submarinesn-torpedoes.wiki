Submarines have three movement modes that control speed and power consumption.

## The Three Modes

| Mode | Speed | Power Consumption | Motor Volume | Motor Pitch |
|------|-------|-------------------|--------------|-------------|
| **Silent** | 3 blocks/second | 1.0x (0.01/tick) | 30% | Low (0.8) |
| **Cruise** | 6 blocks/second | 1.5x (0.015/tick) | 60% | Normal (1.0) |
| **Flank** | 9 blocks/second | 2.5x (0.025/tick) | 100% | High (1.2) |

## Switching Modes

- **Keybind:** Press **V** to cycle through modes (default)
- **Cycle Order:** Silent → Cruise → Flank → Silent
- A message displays confirming the new mode
- Mode changes are instant

## Technical Details

- Movement modes affect maximum speed and power consumption multiplier
- Each mode has different motor sound volume and pitch
- Acceleration and deceleration rates are constant across all modes
- The submarine must be in water and have power to move