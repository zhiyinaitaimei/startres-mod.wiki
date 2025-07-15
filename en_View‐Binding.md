# View-Binding System

This mod adds player view-binding capabilities to KubeJS, allowing the camera to lock onto any entity or a custom camera position.     
The camera entity is invulnerable, invisible, and has no collision box—perfect for spectating, temporary skill-driven perspective shifts, and similar use-cases.   

---

## Basic API Imports
Import the required classes at the top of your KubeJS server script：

```
// Trigonometric utility functions
const TrigUtil = Java.loadClass('com.example.startres.TrigUtil');

// Camera entity provided by the mod
const CameraEntityType = Java.loadClass('com.example.startres.ModEntities').CAMERA.get();

//  Core view-control methods
const ViewHelper = Java.loadClass('com.example.startres.ViewHelper');
```

## Simple Usage
Example: On damage dealt, bind the attacker's view to the target entity:

```
EntityEvents.hurt(event => { // When an entity takes damage
if(event.source.player){ // Only if damage comes from a player
ViewHelper.setCamera(event.source.player,event.entity)// Bind the player's camera to the damaged entity
event.server.scheduleInTicks(80, () => { // Restore the player's own view after 80 ticks
ViewHelper.resetCamera(event.source.player)
})
}})
```

## Camera Usage
Example: Right-click an amethyst shard to bind the player's view to a camera entity at a specific location:

```
ItemEvents.rightClicked('minecraft:amethyst_shard', event => { // Listen for right-click on amethyst shard
let player= event.player

// Relative offset for camera
let distance = 10 // horizontal distance
let height = 4  // vertical offset

// Calculate camera position
let yaw = player.yRot
let rad = (yaw + 180) * TrigUtil.pi() / 180  // convert degrees to radians
let camX = player.x - TrigUtil.sin(rad) * distance 
let camZ = player.z + TrigUtil.cos(rad) * distance
let camY = player.y + height

// Create and configure camera entity
let camera = event.level.createEntity(CameraEntityType)
camera.x = camX 
camera.y = camY
camera.z = camZ 
camera.setCameraYaw(player.yRot)
camera.setCameraPitch(player.xRot)
camera.spawn()

 // Bind player's view to the camera
ViewHelper.setCamera(player, camera)

// After 60 ticks, unbind and remove the camera
event.server.scheduleInTicks(60, () => {
ViewHelper.resetCamera(player)
camera.kill()
})
```

---

## Method Descriptions:
### `ViewHelper.setCamera(player, entity)`

- `player`: the player whose view will be switched  
- `entity`: the target entity to bind to  
**Effect: locks the player's view to the specified entity**

### `ViewHelper.resetCamera(player)`

- `player`: the player to restore  
**Effect: unbinds the view and restores the player's own perspective**

### `camera.setCameraYaw(angle)`

- `angle`: horizontal rotation angle in degrees  
**Effect: sets the camera's horizontal facing direction**

### `camera.setCameraPitch(angle)`

- `angle`: vertical pitch angle in degrees  
**Effect: sets the camera's vertical tilt**