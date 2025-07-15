# Configuration File Guide  

The mod configuration file is located at `.minecraft/config/startres-common.toml`. All changes take effect immediately—no game restart required.

## Follow Settings  
```
follow_distance = 12.0         # Incarnation starts following when player distance exceeds this value (blocks) [1.0~100.0]
stop_follow_distance = 4.0     # Incarnation stops moving when player distance is below this value (blocks) [1.0~50.0]
follow_speed = 1.2             # Movement speed multiplier while following [0.1~5.0]
```

## Mode Settings  
```
mode_switch_enabled = false    # Allow Shift + right-click to switch modes (default: follow; can cycle through wander & idle)
wander_range = 8.0             # Maximum roaming radius when in wander mode [1.0~50.0]
```

## Teleport System  
```
enable_teleport = true         # Allow incarnation teleportation
teleport_distance = 64.0       # Teleport incarnation to owner when distance exceeds this value (blocks) [10.0~1000.0]
```

## Boss-Type Incarnation Boss-Bar Display  
```
hide_incarnation_bossbar = true   # Hide boss-bar for incarnation bosses
bossbar_hide_prefix = "Incarnation:"   # Prefix of boss-bar names to hide
```