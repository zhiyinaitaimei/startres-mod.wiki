# 视角绑定系统

本模组为 KubeJS 提供玩家视角绑定功能，可将视角锁定到任意实体或自定义摄像机位置。  
摄像机实体为**无敌、不可见且无碰撞箱**，适合观察视角,释放技能暂时改变视角等场景。

---

## 基础 API 导入
在 KubeJS 服务端脚本开头导入必要类：

```javascript
// 三角函数工具
const TrigUtil = Java.loadClass('com.example.startres.TrigUtil');

// 模组提供的摄像机实体
const CameraEntityType = Java.loadClass('com.example.startres.ModEntities').CAMERA.get();

// 视角控制核心方法
const ViewHelper = Java.loadClass('com.example.startres.ViewHelper');
```

## 简单用法
示例:造成伤害时绑定自身视角到目标实体上:

```javascript
EntityEvents.hurt(event => { //实体受伤事件
if(event.source.player){ //来自玩家的伤害
ViewHelper.setCamera(event.source.player,event.entity)//绑定视角 ViewHelper.setCamera(需要绑定视角的玩家,绑定目标实体视角)
event.server.scheduleInTicks(80, () => {//80tick后解除视角绑定
ViewHelper.resetCamera(event.source.player)//恢复玩家视角
})
}})
```

## 相机用法
示例:右键紫水晶将玩家视角绑定到特定位置的相机实体上:

```javascript
ItemEvents.rightClicked('minecraft:amethyst_shard', event => {
let player= event.player
let distance = 10//距离
let height = 4 //高度
let yaw = player.yRot
let rad = (yaw + 180) * TrigUtil.pi() / 180 //弧度
let camX = player.x - TrigUtil.sin(rad) * distance 
let camZ = player.z + TrigUtil.cos(rad) * distance
let camY = player.y + height //高度
let camera = event.level.createEntity(CameraEntityType) //相机实体
camera.x = camX //相机位置
camera.y = camY //相机位置
camera.z = camZ //相机位置
camera.setCameraYaw(player.yRot) //相机朝向
camera.setCameraPitch(player.xRot) //相机俯仰
camera.spawn() //生成相机实体
ViewHelper.setCamera(player, camera)//将玩家视角绑定到相机上
event.server.scheduleInTicks(60, () => {//延迟60tick后解除视角绑定
ViewHelper.resetCamera(player)//恢复玩家视角
camera.kill();//移除相机实体
})
```

---

## 方法说明:
### `ViewHelper.setCamera(player, entity)`

- `player`：要被切换视角的玩家  
- `entity`：要绑定的目标实体   
**作用:将玩家视角锁定到指定实体**

### `ViewHelper.resetCamera(player)`

- `player`:要恢复的玩家   
**作用:解除视角绑定,恢复玩家视角**

### `camera.setCameraYaw(angle)`

- `angle`: 水平旋转角度   
**作用:设置摄像机朝向**

### `camera.setCameraPitch(angle)`

- `angle`: 垂直俯仰角度   
**作用:设置摄像机俯仰**
