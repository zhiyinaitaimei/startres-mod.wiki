# 配置文件说明

模组配置文件位于 `.minecraft/config/startres-common.toml`，所有更改无需重启游戏直接生效

##  跟随设置
```
follow_distance = 12.0    # 当玩家距离超过此值(格)时开始跟随 [1.0~100.0]
stop_follow_distance = 4.0 # 当玩家距离小于此值(格)时停止移动 [1.0~50.0]
follow_speed = 1.2        # 跟随移动速度系数 [0.1~5.0]
```

## 模式设置
```
mode_switch_enabled = false # 是否允许Shift+右键切换模式(默认为跟随,可在游荡,待机模式之间切换)
wander_range = 8.0        # 游荡时最大活动半径 [1.0~50.0]
```

## 传送系统
```
enable_teleport = true    # 是否允许化身传送
teleport_distance = 64.0  # 当与化身的距离超过此值(格)时化身传送到主人身边 [10.0~1000.0]
```

##  Boss类型化身血条显示
```
hide_incarnation_bossbar = true # 是否隐藏Boss化身血条
bossbar_hide_prefix = "化身:"   # 需要隐藏的血条名前缀
```