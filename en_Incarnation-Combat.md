# Incarnation Combat System  
A tag-controlled intelligent summon system that allows designated entities to assist players in combat.  
**Core Mechanism**: Entities must possess both `incarnation` and `incarnation_owner_<UUID>` tags.  
Recommended to use with **KubeJS** or other tag-adding methods (this example uses KubeJS 6).

## Basic Configuration
### Required Tags
```javascript
// Make entity become player's incarnation
entity.addTag("incarnation");
entity.addTag("incarnation_owner_" + player.getUuid());
```
- `"incarnation"` - Incarnation identifier tag  
- `"incarnation_owner_" + player.getUuid()` - Owner binding tag  

### Friendly Fire Prevention (KubeJS server script - modify as needed)
```javascript
EntityEvents.hurt(event => {
    // Prevent incarnations attacking allies
    if (!event.entity.getTags().contains('incarnation')) return;
    if (event.source.player && !event.source.player.getTags().contains('pvp')) {
        event.cancel();
    }
});

EntityEvents.hurt(event => {
    // Prevent allies damaging incarnations
    const attacker = event.source.getImmediate() || event.source.getActual();
    if (attacker && attacker.getTags().contains('incarnation')) {
        if (event.entity.isPlayer() || event.entity.getTags().contains('ally')) {
            event.cancel();
        }
    }
});
```

## Advanced Implementation
### Package Import
```javascript
const IncarnationHelper = Java.loadClass("com.example.startres.kubejs.IncarnationKubeJSHelper")
```

### Example 1: Golden Sword Summons Zombified Piglin
Right-click with golden sword to summon a zombified piglin that:
- Fights for 30 seconds
- Gains Strength if player has gold ingots
- Receives +2 attack damage per point of player's attack damage
```javascript
ItemEvents.rightClicked('minecraft:golden_sword', event => {
    if(event.player.potionEffects.isActive('startres:incarnation_cd')) return
    
    // Get player data
    let [px, py, pz] = [event.player.x, event.player.y, event.player.z];
    let uuid = event.player.getUuid();
    let attack = event.player.getAttribute('minecraft:generic.attack_damage').getValue();
    
    // Check for gold ingot
    let hasGold = false;
    for (let i = 0; i < event.player.inventory.getContainerSize(); i++) {
        if (event.player.inventory.getItem(i)?.id === 'minecraft:gold_ingot') {
            hasGold = true;
            break;
        }
    }

    // Create incarnation
    let incarnation = event.level.createEntity("minecraft:zombified_piglin")
        .setPosition(px, py+1, pz)
        .addTag("incarnation")
        .addTag("incarnation_owner_" + uuid)
        .setCustomName("Incarnation: Zombified Piglin")
        .setItemSlot('mainhand', 'minecraft:golden_sword')
        .modifyAttribute('minecraft:generic.attack_damage', 'kubejs_incarnation_id16_1', 2*attack, 'addition');

    // Apply effects
    incarnation.potionEffects
        .add('startres:incarnation_life', 30*20, 0, false, false)
        .add('startres:immune_all_neg', -1, 4, false, false);
    
    if (hasGold) incarnation.potionEffects.add('minecraft:strength', 900, 1, false, false);
    
    // Finalize
    event.player.potionEffects.add('startres:incarnation_cd', 50*20, 0, false, false);
    incarnation.spawn();
    IncarnationHelper.setupFollowIncarnation(incarnation);  // Inject AI
});
```

### Example 2: Totem Summons Evoker with Vex Minions
```javascript
ItemEvents.rightClicked('minecraft:totem_of_undying', event => {
    if(event.player.potionEffects.isActive('startres:incarnation_cd')) return;
    
    let incarnation = event.level.createEntity("minecraft:evoker")
        .setPosition(event.player.x, event.player.y+1, event.player.z)
        .addTag("incarnation")
        .addTag("incarnation_owner_" + event.player.getUuid())
        .setCustomName("Incarnation: Evoker")
        .potionEffects.add('startres:incarnation_life', 20*20, 0, false, false)
        .add('startres:immune_all_neg', -1, 4, false, false);
    
    event.player.potionEffects.add('startres:incarnation_cd', 30*20, 0, false, false);
    incarnation.spawn();
    IncarnationHelper.setupFollowIncarnation(incarnation);
});

// Vex minion handler
EntityEvents.spawned('minecraft:vex', event => {
    let owner = event.entity.getOwner();
    if(owner?.getTags().contains('incarnation')) {
        let ownerTag = owner.getTags().find(tag => tag.startsWith('incarnation_owner_'));
        if (ownerTag) {
            event.entity
                .addTag("incarnation")
                .setCustomName("Incarnation: Vex")
                .addTag("incarnation_owner_" + ownerTag.substring('incarnation_owner_'.length))
                .potionEffects.add('startres:immune_all_neg', -1, 4, false, false)
                .add('startres:incarnation_life', 30*20, 0, false, false);
            IncarnationHelper.setupFollowIncarnation(event.entity);
        }
    }
});
```

## AI Behavior
### Target Priority
1. Player's current attack target  
2. Most recent attacker  
3. Hostile targets (prioritizing closest)  
4. Targets engaged by allied incarnations  

### Special Features
- Immediate target switching when player attacks  
- Requires separate friendly-fire prevention scripts  

## Compatibility Notes
### Known Issues
- Most entities work automatically  
- Summoner-type entities require manual adaptation  
- Custom boss health bars may not hide automatically  
- Area-effect entities may need special handling  

### Pro Tips
For non-following incarnations (rare), use tracking scripts like:
```javascript
function followOwner(incarnation, player) {
    if (!incarnation.isAlive() || !player.isAlive()) return;
    
    let dx = player.x - incarnation.x;
    let dy = (player.y + player.getEyeHeight()/2) - incarnation.y;
    let dz = player.z - incarnation.z;
    let dist = Math.sqrt(dx*dx + dy*dy + dz*dz);
    
    if (dist > 5) {
        let speed = Math.min(1.2, (dist-10)*0.2 + 0.5);
        incarnation.setMotion(dx/dist*speed, dy/dist*speed, dz/dist*speed);
    }
    event.server.scheduleInTicks(20, () => followOwner(incarnation, player));
}
```

## Potion Effects
| Effect ID | Purpose |
|-----------|---------|
| `startres:incarnation_life` | Duration timer (auto-removes incarnation) |
| `startres:incarnation_cd` | Summon cooldown |
| `startres:immune_all_neg` | Full debuff immunity |
| `startres:incarnation_no_fall` | Fall damage immunity | 