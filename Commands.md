# 命令参考

所有管理命令需要 `zombie.run.admin` 权限。

## 主命令 `/zr`

```
/zr help                查看帮助
/zr start               手动开始游戏
/zr reload              热重载配置文件
/zr debug               切换 Debug 模式（免费商店）
/zr reset               重置所有玩家数据
```

## 门管理 `/zr doors`

### 添加门

```bash
/zr doors add <x1> <y1> <z1> <x2> <y2> <z2> <mode> [门号] [delay]
```

| mode | 说明 |
|---|---|
| `normal` | 普通门，人类通过按钮触发，需要门号和 delay |
| `player` | 开局时自动对人类开启 |
| `zombie` | 开局时延迟对僵尸开启 |
| `start` | 游戏开始时自动开启 |

示例：
```bash
/zr doors add 10 64 10 10 66 20 normal 1 5
```

> 添加时自动扫描门区域所有方块，关门时精确恢复原始方块。

### 其他操作

```bash
/zr doors remove <门名>       删除门
/zr doors list                列出所有门
/zr doors reset <门名>        重置门为关闭状态
```

## 门特殊行为 `/zr door behavior`

关门后自动触发传送（电梯/地铁/机场专线）。

```bash
# 电梯：垂直传送到目标 Y（保持 XZ 不变）
/zr door behavior set <门名> elevator <target-y> [countdown默认5]

# 地铁：传送到绝对坐标
/zr door behavior set <门名> subway <x> <y> <z> ["线路名"] [countdown默认10]

# 机场专线：延迟传送
/zr door behavior set <门名> airport <x> <y> <z> [delay-ticks默认60]

# 查看 / 移除
/zr door behavior info <门名>
/zr door behavior remove <门名>
```

> 详见 [门系统](Door-System#特殊传送行为)。

## 按钮管理 `/zr buttons`

```bash
# 添加普通开门按钮
/zr buttons add <x> <y> <z> normal <门号>

# 添加撤离按钮（直升机）
/zr buttons add <x> <y> <z> escape

# 删除 / 列出
/zr buttons remove <名称>
/zr buttons list
```

## 重生点管理 `/zr spawn`

```bash
/zr spawn wait                  # 等待大厅重生点
/zr spawn player                # 人类开局重生点
/zr spawn zombie                # 僵尸重生点
/zr spawn alpha                 # 母体重生点
/zr spawn door-player <门号>   # 关门时门外的玩家重生点
/zr spawn door-zombie <门号>   # 关门时门外的僵尸重生点
/zr spawn remove <名称>         # 删除
/zr spawn list                  # 列出
```

> 坐标自动使用执行命令时玩家所站位置。

## 玩家命令

| 命令 | 说明 | 权限 |
|---|---|---|
| `/zr shop` | 打开武器商店 | 玩家 |
| `/zr select <编号>` | 选择预购武器（开局发放） | 玩家 |
| `/zr unselect` | 取消预购 | 玩家 |
| `/zr randomgun` | 随机抽取一把枪 | 玩家 |
| `/zr lobby` | 返回等待大厅 | 玩家 |
| `/zr profile [玩家]` | 查看档案（等级/称号/统计） | 玩家 |
| `/zr quest` | 查看任务面板 | 玩家 |
| `/zr title [称号名]` | 装备/打开称号选择 | 玩家 |
| `/zr transfer <玩家>` | 送硬币给其他玩家 | 玩家 |

## 经济命令 `/zr coins`

```bash
/zr coins add <玩家> <数量>    增加硬币
/zr coins remove <玩家> <数量> 扣除硬币
/zr coins set <玩家> <数量>    设置硬币
/zr coins get <玩家>           查询硬币
/zr coins top                  查看排行榜
```

## XP 管理 `/zr xp` / `/zr level`

```bash
/zr xp add <玩家> <数量>       增加经验
/zr xp set <玩家> <数量>       设置经验
/zr level set <玩家> <等级>    设置等级
```

## 调试命令

```bash
/doorperf                      过门检测性能测试
/zr weapon create <id> <material> <damage> <price>   创建新武器配置
```

## PlaceholderAPI 占位符

如果安装了 PlaceholderAPI，以下占位符可用：

| 占位符 | 值 |
|---|---|
| `%zombierun_human_count%` | 人类数量 |
| `%zombierun_zombie_count%` | 僵尸数量 |
| `%zombierun_alpha_zombie_name%` | 母体名称 |
| `%zombierun_alpha_zombie_health%` | 母体血量 |
| `%zombierun_game_state%` | 游戏状态 |
| `%zombierun_level%` | 当前等级 |
| `%zombierun_xp%` | 当前经验 |
| `%zombierun_title%` | 装备的称号 |
| `%zombierun_total_kills%` | 总击杀数 |
| `%zombierun_coins%` | 硬币数 |
| `%zombierun_stamina%` | 当前体力 |
| `%zombierun_stamina_bar%` | 体力条 |
| `%zombierun_room%` | 当前房间号 |
| `%zombierun_team%` | 当前队伍 |
