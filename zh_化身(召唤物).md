# 化身战斗系统   
通过标签控制的智能召唤物系统，可让指定实体协助玩家作战。  
**核心机制**：实体需拥有 `incarnation` 和 `incarnation_owner_<UUID>` 标签。   
建议配合**kubejs**或者是其他能够添加标签的方式配合使用,这里使用的是kubejs6

## 基础配置
### 必需标签
```javascript
Make the entity become the player's incarnation
entity.addTag("incarnation");
entity.addTag("incarnation_owner_" + player.getUuid());
```
- `"incarnation"`化身标签   
- `"incarnation_owner_" + player.getUuid()`化身主人   

### 防误伤配置(kubejs服务端脚本,具体根据需求修改)
```
EntityEvents.hurt(event => {
    // 防止化身攻击友军
    if (!event.entity.getTags().contains('incarnation')) return;
    if (event.source.player && !event.source.player.getTags().contains('pvp')) {
        event.cancel();
    }
});

EntityEvents.hurt(event => {
    // 防止友军伤害化身
    const attacker = event.source.getImmediate() || event.source.getActual();
    if (attacker && attacker.getTags().contains('incarnation')) {
        if (event.entity.isPlayer() || event.entity.getTags().contains('ally')) {
            event.cancel();
        }
    }
});
```

## 完整用法
导入所需的包
```
const IncarnationHelper = Java.loadClass("com.example.startres.kubejs.IncarnationKubeJSHelper")
```

 示例:手持金剑右键召唤僵尸猪灵作战30秒,如果背包中有金锭则僵尸猪人额外获得力量buff,并且每1点攻击伤害会使僵尸猪灵的攻击伤害增加2点
```
ItemEvents.rightClicked('minecraft:golden_sword', event => {//物品右键事件:金剑
if(event.player.potionEffects.isActive('startres:incarnation_cd')) return //处于CD则直接返回

//获取信息
let px = event.player.x //获取玩家X坐标
let py = event.player.y //获取玩家Y坐标
let pz = event.player.z //获取玩家Z坐标
let uuid = event.player.getUuid() //获取玩家UUID
let attack = event.player.getAttribute('minecraft:generic.attack_damage').getValue() //获取玩家的攻击伤害
let inventory = event.player.inventory //获取玩家的物品
let hasHydraHeart = false //设置为否
 for (let i = 0; i < inventory.getContainerSize(); i++) { //遍历玩家背包
let item = inventory.getItem(i)
if (item && item.id === 'minecraft:gold_ingot') { //是否拥有金锭
hasHydraHeart = true //设置为是
break
}}

//召唤设置
let incarnation = event.level.createEntity("minecraft:zombified_piglin") //设置僵尸猪灵实体
incarnation.setPosition(px, py+1, pz) //设置生成位置
incarnation.addTag("incarnation") //添加化身标签
incarnation.addTag("incarnation_owner_" + uuid) //设置主人
incarnation.setCustomName("化身:僵尸猪灵") // 设置名字
incarnation.setItemSlot('mainhand', 'minecraft:golden_sword') //设置主手物品为金剑
incarnation.potionEffects.add('startres:incarnation_life', 30 * 20, 0,false,false)//设置化身持续时间
incarnation.potionEffects.add('startres:immune_all_neg',-1,4,false,false)//免疫负面效果
event.player.potionEffects.add('startres:incarnation_cd', 50*20, 0,false,false) //设置化身默认冷却
incarnation.modifyAttribute('minecraft:generic.attack_damage','kubejs_incarnation_id16_1',2*attack,'addition')//根据玩家的攻击伤害获得额外攻击伤害
if (hasHydraHeart) { //如果拥有金锭
incarnation.potionEffects.add('minecraft:strength', 900, 1, false, false)} //获得力量buff
incarnation.spawn()//生成化身实体
IncarnationHelper.setupFollowIncarnation(incarnation)  //注入AI
})
```

示例:如果化身能够召唤召唤物,那么需要手动给它适配,这是简单的kubejs适配示例:例如手持不死图腾右键召唤唤魔者
```
ItemEvents.rightClicked('minecraft:totem_of_undying', event => {
if(event.player.potionEffects.isActive('startres:incarnation_cd')) return //处于CD则直接返回

//获取信息
let px = event.player.x
let py = event.player.y
let pz = event.player.z
let uuid = event.player.getUuid()

//召唤设置
let incarnation = event.level.createEntity("minecraft:evoker")
incarnation.setPosition(px, py+1, pz)
incarnation.addTag("incarnation") //化身标签
incarnation.addTag("incarnation_owner_" + uuid)
incarnation.setCustomName("化身:唤魔者") // 设置名字
incarnation.potionEffects.add('startres:incarnation_life', 20 * 20, 0,false,false)//化身持续时间
incarnation.potionEffects.add('startres:immune_all_neg',-1,4,false,false)//免疫负面效果
event.player.potionEffects.add('startres:incarnation_cd', 30*20, 0,false,false) //设置化身默认冷却
incarnation.spawn()//生成化身
IncarnationHelper.setupFollowIncarnation(incarnation)  //注入AI
})

EntityEvents.spawned('minecraft:vex',event=>{ //实体生成事件,生成恼鬼时执行
let owner = event.entity.getOwner()       //获取实体主人
if(owner.getTags().contains('incarnation')){   //如果实体主人有化身标签
let playeruuid = owner.getTags().filter(tag => tag.startsWith('incarnation_owner_')) //获取主人的主人的UUID
let uuid = playeruuid[0].substring('incarnation_owner_'.length) //获取标签字符串
event.entity.addTag("incarnation") //设置化身标签
event.entity.setCustomName("化身:恼鬼") // 设置名字
event.entity.addTag("incarnation_owner_" + uuid) //设置化身主人UUID
event.entity.potionEffects.add('startres:immune_all_neg',-1,4,false,false)//免疫负面效果
event.entity.potionEffects.add('startres:incarnation_life', 30 * 20, 0,false,false)//化身持续时间
IncarnationHelper.setupFollowIncarnation(incarnation)  //注入AI
}
})//唤魔者召唤的恼鬼自动检测主人(玩家)
```

## 战斗AI特性
### 目标优先级
1.玩家当前正在攻击的目标   
2.最近攻击过玩家的目标   
3.主动攻击与玩家有仇恨的目标,如果有多个则优先攻击与玩家最近的目标   
4.主动攻击其他同一个主人的化身正在攻击的目标   

### 特殊机制
玩家主动攻击时会立刻切换攻击目标到玩家当前正在攻击的目标   
规避友军的伤害需要在kubejs配置防止互伤的脚本

## 注意事项
### 兼容性问题
大部分实体都能自动适配这套AI,但是依旧存在部分特殊AI的实体依旧会攻击玩家,当然这只是极少数,绝大多数都能够适配   
具有召唤物的实体需要进行手动写脚本适配,如示例中的唤魔者召唤的恼鬼   
模组内带有隐藏化身Boss血条的功能(不会影响正常Boss),它能隐藏常规的Boss血条,对于一些定制的Boss血条可能是用了其他渲染方式无法隐藏,如果您需要隐藏可以尝试在定制Boss血条的模组配置中关闭使用定制Boss血条的选项   
有非造成伤害直接范围施加负面效果的实体需要单独做适配,使用kubejs或者是其他方法来移除或是让玩家免疫这个实体施加的负面

### 额外提示
对于一些不会主动跟随您的化身(一般来说都会跟随,少部分实体原生AI没有跟随可能会导致化身不会跟随您)可以使用这个脚本来让它存在时间内会跟随您   
这里使用`Mowzie's Mobs`的实体:`lantern`作为示例,您可以按照实际效果来随意修改和调整:
```
ItemEvents.rightClicked('minecraft:emerald', event => {
let px = event.player.x
let py = event.player.y
let pz = event.player.z
let uuid = event.player.getUuid()
let fu = event.player.getAttribute('zhiyinapis:harmfule').getValue()
let incarnation = event.level.createEntity("mowziesmobs:lantern")
incarnation.setPosition(px, py+1, pz)
incarnation.addTag("incarnation") //化身标签
incarnation.addTag("ally") //友军标签
incarnation.addTag("incarnation_owner_" + uuid)
incarnation.setCustomName("化身:荧光浮灯") // 设置名字
incarnation.potionEffects.add('startres:incarnation_life', 30 * 20, 0,false,false)//化身持续时间
incarnation.potionEffects.add('kubejs:invincible', 10 * 20, 0,false,false)//无敌
incarnation.potionEffects.add('more_potion_effects:immune',-1,4,false,false)//免疫负面效果
event.player.potionEffects.add('startres:incarnation_cd', 50*20, 0,false,false) //设置化身默认冷却
let base = incarnation.maxHealth
let health = 20 * fu
incarnation.setMaxHealth(base+health) //额外生命值
incarnation.setHealth(base+health) //额外生命值
incarnation.spawn()//生成化身
IncarnationHelper.setupFollowIncarnation(incarnation)  //注入AI
event.player.getCooldowns().addCooldown(event.item, 20 * 60)

})

EntityEvents.spawned('mowziesmobs:lantern',event =>{ //检测mowziesmobs:lantern生成
    if (!event.entity.getTags().contains('incarnation')) return //如果没有化身标签则退出
    let incarnation = event.entity  //获取化身实体
    let playeruuid = incarnation.getTags().find(tag => tag.startsWith('incarnation_owner_'))//分割tag
    if (!playeruuid) return  //如果没有化身拥有者则退出
    let uuid = playeruuid.substring('incarnation_owner_'.length) //获取拥有者uuid
    let player = event.server.getPlayer(uuid) //使用UUID获取拥有者实体
    if (!player) return //如果没有拥有者则退出

    // 化身跟随函数
    function followOwner() { //定时检测化身位置
    if (!incarnation.isAlive() || !player.isAlive()) return
    let dx = player.x - incarnation.x
    let dy = (player.y + player.getEyeHeight()/2) - incarnation.y
    let dz = player.z - incarnation.z
    let dist = Math.sqrt(dx*dx + dy*dy + dz*dz)
    if (dist > 5) {
    // 计算单位向量
    let speed = Math.min(1.2, (dist-10)*0.2 + 0.5) // 距离越远速度越快，最大1.2
    incarnation.setMotion((dx / dist) * speed,(dy / dist) * speed,(dz / dist) * speed)
        }
    event.server.scheduleInTicks(20, followOwner) //每1秒检测一次(可以调整)
    }
    followOwner()
})
```


## 药水效果
### 模组提供了以下几种药水效果:
`startres:incarnation_life` **化身持续时间**:持续时间结束后会移除化身   
`startres:incarnation_cd` **化身召唤冷却**:提供的冷却判断药水效果,它只是作为一种防止一次性用多物品召唤多个化身的手段,您也可以使用   
`startres.immune_all_neg` **恒净之躯** :免疫一切负面状态效果   
`startres.incarnation_no_fall` **免疫跌落** :免疫摔落伤害,一般用于具有击飞范围实体能力的化身,让玩家防止被击飞后受到伤害,或者您也可以单独做适配