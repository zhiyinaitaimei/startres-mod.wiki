# Incarnation Combat System  
A smart-summon system controlled by tags, allowing designated entities to fight alongside the player.  
**Core Mechanic**: the entity must carry the tags `incarnation` and `incarnation_owner_<UUID>`.  
It is recommended to use **KubeJS** or any other method that can add tags; here we use KubeJS 6.

## Basic Configuration  
### Required Tags  
```javascript  
// Make the entity become the player's incarnation  
entity.addTag("incarnation");  
entity.addTag("incarnation_owner_" + player.getUuid());  
```  
- `"incarnation"` incarnation tag  
- `"incarnation_owner_" + player.getUuid()` incarnation owner tag  

### Friendly-Fire Prevention (KubeJS server script, adjust as needed)  
```  
EntityEvents.hurt(event => {  
    // Prevent incarnation from attacking allies  
    if (!event.entity.getTags().contains('incarnation')) return;  
    if (event.source.player && !event.source.player.getTags().contains('pvp')) {  
        event.cancel();  
    }  
});  

EntityEvents.hurt(event => {  
    // Prevent allies from damaging incarnation  
    const attacker = event.source.getImmediate() || event.source.getActual();  
    if (attacker && attacker.getTags().contains('incarnation')) {  
        if (event.entity.isPlayer() || event.entity.getTags().contains('ally')) {  
            event.cancel();  
        }  
    }  
});  
```

## Full Usage
Example: Right-click with a golden sword to summon a zombified piglin to fight for 30 seconds. If the player carries a gold ingot, the piglin gains Strength, and every 1 point of the player's attack damage increases the piglin's attack damage by 2.
```
ItemEvents.rightClicked('minecraft:golden_sword', event => { // item right-click event: golden sword
if(event.player.potionEffects.isActive('startres:incarnation_cd')) return // if on cooldown, exit immediately

// gather info
let px = event.player.x // get player's X coordinate
let py = event.player.y // get player's Y coordinate
let pz = event.player.z // get player's Z coordinate
let uuid = event.player.getUuid() // get player's UUID
let attack = event.player.getAttribute('minecraft:generic.attack_damage').getValue() // get player's attack damage
let inventory = event.player.inventory // get player's inventory
let hasHydraHeart = false // default to false
 for (let i = 0; i < inventory.getContainerSize(); i++) { // iterate through player's inventory
let item = inventory.getItem(i)
if (item && item.id === 'minecraft:gold_ingot') { // if carrying a gold ingot
hasHydraHeart = true // set to true
break
}}

// summoning setup
let incarnation = event.level.createEntity("minecraft:zombified_piglin") // set entity to zombified piglin
incarnation.setPosition(px, py+1, pz) // set spawn position
incarnation.addTag("incarnation") // add incarnation tag
incarnation.addTag("incarnation_owner_" + uuid) // set owner
incarnation.setCustomName("Incarnation: Zombified Piglin") // set custom name
incarnation.setItemSlot('mainhand', 'minecraft:golden_sword') // set main-hand item to golden sword
incarnation.potionEffects.add('startres:incarnation_life', 30 * 20, 0,false,false)// set incarnation duration
incarnation.potionEffects.add('startres:immune_all_neg',-1,4,false,false)// immunity to negative effects
event.player.potionEffects.add('startres:incarnation_cd', 50*20, 0,false,false) // set default incarnation cooldown
incarnation.modifyAttribute('minecraft:generic.attack_damage','kubejs_incarnation_id16_1',2*attack,'addition')// bonus attack damage based on player's attack
if (hasHydraHeart) { // if carrying a gold ingot
incarnation.potionEffects.add('minecraft:strength', 900, 1, false, false)} // gain strength buff
incarnation.spawn()// spawn incarnation
})
```

Example: If the incarnation can summon minions, you must manually adapt them. Below is a simple KubeJS adaptation: right-click with a totem of undying to summon an evoker.
```
ItemEvents.rightClicked('minecraft:totem_of_undying', event => {
if(event.player.potionEffects.isActive('startres:incarnation_cd')) return // if on cooldown, exit immediately

// gather info
let px = event.player.x
let py = event.player.y
let pz = event.player.z
let uuid = event.player.getUuid()

// summoning setup
let incarnation = event.level.createEntity("minecraft:evoker")
incarnation.setPosition(px, py+1, pz)
incarnation.addTag("incarnation") // incarnation tag
incarnation.addTag("incarnation_owner_" + uuid)
incarnation.setCustomName("Incarnation: Evoker") // set custom name
incarnation.potionEffects.add('startres:incarnation_life', 20 * 20, 0,false,false)// incarnation duration
incarnation.potionEffects.add('startres:immune_all_neg',-1,4,false,false)// immunity to negative effects
event.player.potionEffects.add('startres:incarnation_cd', 30*20, 0,false,false) // set default incarnation cooldown
incarnation.spawn()// spawn incarnation
})

EntityEvents.spawned('minecraft:vex',event=>{ // entity spawn event, triggered when a vex spawns
let owner = event.entity.getOwner()       // get the owner of the entity
if(owner.getTags().contains('incarnation')){   // if the owner has the incarnation tag
let playeruuid = owner.getTags().filter(tag => tag.startsWith('incarnation_owner_')) // get the owner's owner's UUID
let uuid = playeruuid[0].substring('incarnation_owner_'.length) // extract UUID from tag
event.entity.addTag("incarnation") // set incarnation tag
event.entity.setCustomName("Incarnation: Vex") // set custom name
event.entity.addTag("incarnation_owner_" + uuid) // set incarnation owner UUID
event.entity.potionEffects.add('startres:immune_all_neg',-1,4,false,false)// immunity to negative effects
event.entity.potionEffects.add('startres:incarnation_life', 30 * 20, 0,false,false)// incarnation duration
}
})// vexes summoned by the evoker automatically detect the owner (player)
```

## Combat AI Features
### Target Priority
1. The target the player is currently attacking  
2. The target that most recently attacked the player  
3. Actively attack any target that has aggro on the player; if multiple exist, prefer the closest one to the player  
4. Actively attack the same target that another incarnation with the same owner is attacking  

### Special Mechanics
When the player initiates an attack, the incarnation will immediately switch its attack target to the entity the player is currently attacking  
To prevent friendly-fire damage, configure the anti-harm script in KubeJS

## Compatibility Notes
### Compatibility Issues
Most entities automatically adapt to this AI, but a very small number with special AI may still attack the player  
Entities with summons require manual scripting for adaptation (e.g., the vex summoned by the evoker in the example)  
The mod includes a feature that hides boss health bars for incarnations (does not affect real bosses). Custom boss bars rendered by other methods may not be hidden; if hiding is needed, try disabling custom boss bars in the target mod’s config  
Entities that apply negative effects in a non-damage, area-based way need individual adaptation—use KubeJS or other means to remove or grant immunity to those effects

### Extra Tips
For incarnations that do not actively follow you (most will, but a few whose native AI lacks follow behavior may not), you can use the following script to make them follow for their entire lifetime  
Example uses the entity `lantern` from **Mowzie's Mobs**; adjust freely for your needs:
```
ItemEvents.rightClicked('minecraft:emerald', event => {
let px = event.player.x
let py = event.player.y
let pz = event.player.z
let uuid = event.player.getUuid()
let fu = event.player.getAttribute('zhiyinapis:harmfule').getValue()
let incarnation = event.level.createEntity("mowziesmobs:lantern")
incarnation.setPosition(px, py+1, pz)
incarnation.addTag("incarnation") // incarnation tag
incarnation.addTag("ally") // ally tag
incarnation.addTag("incarnation_owner_" + uuid)
incarnation.setCustomName("Incarnation: Lantern") // set name
incarnation.potionEffects.add('startres:incarnation_life', 30 * 20, 0,false,false)// incarnation duration
incarnation.potionEffects.add('kubejs:invincible', 10 * 20, 0,false,false)// invincible
incarnation.potionEffects.add('more_potion_effects:immune',-1,4,false,false)// immune to negative effects
event.player.potionEffects.add('startres:incarnation_cd', 50*20, 0,false,false) // set default incarnation cooldown
let base = incarnation.maxHealth
let health = 20 * fu
incarnation.setMaxHealth(base+health) // extra health
incarnation.setHealth(base+health) // extra health
incarnation.spawn()// spawn incarnation
event.player.getCooldowns().addCooldown(event.item, 20 * 60)

})

EntityEvents.spawned('mowziesmobs:lantern',event =>{ // detect lantern spawn
    if (!event.entity.getTags().contains('incarnation')) return // exit if no incarnation tag
    let incarnation = event.entity  // get incarnation entity
    let playeruuid = incarnation.getTags().find(tag => tag.startsWith('incarnation_owner_'))// extract tag
    if (!playeruuid) return  // exit if no owner tag
    let uuid = playeruuid.substring('incarnation_owner_'.length) // get owner uuid
    let player = event.server.getPlayer(uuid) // get player entity by UUID
    if (!player) return // exit if no owner found

    // incarnation follow function
    function followOwner() { // periodic position check
    if (!incarnation.isAlive() || !player.isAlive()) return
    let dx = player.x - incarnation.x
    let dy = (player.y + player.getEyeHeight()/2) - incarnation.y
    let dz = player.z - incarnation.z
    let dist = Math.sqrt(dx*dx + dy*dy + dz*dz)
    if (dist > 5) {
    // calculate unit vector
    let speed = Math.min(1.2, (dist-10)*0.2 + 0.5) // faster when farther, capped at 1.2
    incarnation.setMotion((dx / dist) * speed,(dy / dist) * speed,(dz / dist) * speed)
        }
    event.server.scheduleInTicks(20, followOwner) // check every second (adjustable)
    }
    followOwner()
})
```

## Potion Effects
### The mod provides the following potion effects:
`startres:incarnation_life` **Incarnation Lifespan**: removes the incarnation when the duration ends  
`startres:incarnation_cd` **Incarnation Cooldown**: a cooldown effect used to prevent spam-summoning multiple incarnations with multiple items; you may also use your own method  
`startres.immune_all_neg` **Pristine Body**: immunity to all negative status effects  
`startres.incarnation_no_fall` **Fall Immunity**: immunity to fall damage, generally for incarnations that can knock entities airborne; prevents players from taking fall damage after being launched, or you can adapt separately