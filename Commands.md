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

### 选区工具

```bash
/zr postool                     获得木棍选区棒（再输一次关闭）
左键方块 → pos1                  第一个角
右键方块 → pos2                  第二个角
```

> postool 选区同时用于门的两个角坐标和特殊行为的目标坐标。

### 添加门

```bash
# postool 选区后（推荐）
/zr doors add normal                         # 自动分配门号，默认 duration
/zr doors add normal -g subway_line1 20      # 门组 + duration=20
/zr doors add player                         # 人类起始门
/zr doors add zombie                         # 僵尸起始门

# 手打坐标（兼容旧方式）
/zr doors add <x1> <y1> <z1> <x2> <y2> <z2> <mode>
```

| mode | 说明 |
|---|---|
| `normal` | 普通门，人类通过按钮触发。门号自动递增 |
| `player` | 开局自动对人类开启（无门号） |
| `zombie` | 开局延迟对僵尸开启（无门号） |
| `start` | 游戏开始时自动开启（无门号） |

> 添加时自动扫描门区域所有方块，关门时精确恢复原始方块。

### 编辑 / 其他操作

```bash
/zr doors edit <门名> duration <秒>         # 修改开关门倒计时
/zr doors edit <门名> door-number <新号>     # 修改门号
/zr doors edit <门名> group <新组名>         # 修改所属组

/zr doors info <门名>                       # 查看详情
/zr doors list                              # 列出所有门
/zr doors remove <门名>                     # 删除门
/zr doors reset <门名>                      # 重置为关闭状态
```

## 门特殊行为 `/zr door behavior`

关门后自动触发传送（电梯/地铁/机场专线）。**支持人类和僵尸独立目标坐标**。

使用 `/zr postool` 选区后可直接用选区坐标，无需手打：

```bash
# postool：pos1 = 人类目标，pos2 = 僵尸目标（可选）

# 地铁：立即传送到绝对坐标
/zr door behavior set <门号> subway "线路名"
/zr door behavior set <门号> subway "线路名" <hx> <hy> <hz> [zx] [zy] [zz]

# 电梯：垂直传送到目标 Y（保持 XZ 不变）
/zr door behavior set <门号> elevator
/zr door behavior set <门号> elevator <人类Y> [僵尸Y]

# 机场专线：延迟传送
/zr door behavior set <门号> airport [delayTicks]

# 查看 / 移除
/zr door behavior info <门号>
/zr door behavior remove <门号>
```

> 按门号操作，同组门自动全部生效。详见 [门系统](Door-System#特殊传送行为)。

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
