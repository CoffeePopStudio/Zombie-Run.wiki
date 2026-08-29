# 命令参考

当前为 **v2** 命令体系。

- 管理命令需要 `zombie.run.v2.admin`
- 玩家命令需要 `zombie.run.v2.player`
- v1 兼容命令 `/zr` 会自动映射到 `/zr2`

## 主命令

```bash
/zr2 help               查看帮助
/zr2 version            查看版本
/zr2 reload             热重载 settings/arena/weapon/tasks/combat/stamina
/zr2 debug              切换 debug 日志（管理员）
/zr2 lobby              返回当前世界等待大厅
```

## 懒人建门 `/zr2 door add`

推荐流程：

```bash
/zr2 postool
# 左键选墙面一个角
# 右键选墙面另一个角
# 然后站在“玩家等门的那一侧”
/zr2 door add normal
```

- 当前世界没有 arena 时，会自动创建 arena
- 会自动推断 `axis`（墙面法线/穿行方向）
- 会自动推断 `front`（终点侧；你站在起点侧，front 自动设为另一侧）
- `axis` / `front` 也可以手动指定

门模式：

| 模式 | 说明 |
|---|---|
| `normal` | 普通门，人类通过按钮触发，自动分配门号 |
| `player` | 人类起始门，开局自动开启（无门号） |
| `zombie` | 僵尸起始门，开局延迟开启（无门号） |
| `start` | START 门，游戏开始即开启（无门号） |

示例：

```bash
# 普通门
/zr2 door add normal

# 人类起始门
/zr2 door add player

# 僵尸起始门
/zr2 door add zombie

# START 门
/zr2 door add start

# 手动指定 arena 和 axis/front
/zr2 door add --arena mymap 10 64 100 10 64 120 x positive
```

v1 兼容写法：

```bash
/zr doors add normal
/zr doors add player
/zr doors add zombie
/zr doors add start
```

## 门管理

```bash
/zr2 door list [世界]
/zr2 door info <id>
/zr2 door test <id>
/zr2 door trigger <门号>
/zr2 door remove <id>
/zr2 door edit <id> [--open N] [--close N] [--group G] [--mode MODE] [--number N]
/zr2 door reset
/zr2 door behavior info <id>
/zr2 door behavior set <id> <elevator|subway|airport> [--human x,y,z] [--zombie x,y,z] [--line name] [--countdown n]
/zr2 door behavior remove <id>
```

## 按钮管理

```bash
/zr2 button add [--arena <名称>] <x> <y> <z> normal <门号...>
/zr2 button add [--arena <名称>] <x> <y> <z> escape
/zr2 button remove <id>
/zr2 button list [世界]
```

## 重生点管理

```bash
/zr2 respawn add [--arena <名称>] <type> <x> <y> <z> [door-number] [yaw] [pitch]
/zr2 respawn remove <id>
/zr2 respawn list [世界]
```

`type`：`WAIT` / `PLAYER` / `ZOMBIE` / `ZOMBIE_MAIN` / `DOOR_PLAYER` / `DOOR_ZOMBIE`

## 对局管理

```bash
/zr2 game list
/zr2 game status <世界>
/zr2 game start <世界>
/zr2 game end <世界> <human|zombie>
/zr2 game reset <世界>
```

## 武器管理

```bash
/zr2 weapon list
/zr2 weapon info <id>
/zr2 weapon add <id> <type> <category> <price> [name]
/zr2 weapon remove <id>
/zr2 weapon give <id>
/zr2 weapon random [category]
/zr2 weapon select <id>
/zr2 weapon unselect
```

## 玩家数据 / 经济

```bash
/zr2 profile [玩家]
/zr2 coins add <数量>
/zr2 coins give <玩家> <数量>
/zr2 coins remove <玩家> <数量>
/zr2 coins set <玩家> <数量>
/zr2 coins get <玩家>
/zr2 coins spend <数量>
/zr2 coins transfer <玩家> <数量>
/zr2 coins top [数量]
/zr2 xp add <玩家> <数量>
/zr2 xp set <玩家> <数量>
/zr2 level set <玩家> <等级>
/zr2 reset <玩家>
/zr2 title set <玩家> [称号]
/zr2 title clear <玩家>
```

## GUI / 任务

```bash
/zr2 menu profile
/zr2 menu shop
/zr2 menu tasks
/zr2 menu titles
/zr2 task list
/zr2 task claim <任务id>
```

## MapFlow 地图流程

```bash
/zr2 mapflow list
/zr2 mapflow info <arena>
/zr2 mapflow init <arena>
/zr2 mapflow set <arena> <key> <value>
/zr2 mapflow stage add <arena> <id> <门号...> [label]
/zr2 mapflow stage set <arena> <id> <门号...>
/zr2 mapflow stage next <arena> <id> <nextId|none>
/zr2 mapflow stage remove <arena> <id>
/zr2 mapflow finish <arena> door <门号>
/zr2 mapflow finish <arena> extraction
/zr2 mapflow remove <arena>
```

## v1 迁移

```bash
/zr2 v1 migrate
/zr2 v1 migrate-data [--overwrite]
```

## v1 兼容命令

以下 `/zr` 命令会自动映射到 v2：

```bash
/zr doors ...          → /zr2 door ...
/zr buttons ...        → /zr2 button ...
/zr spawn ...          → /zr2 respawn ...
/zr start              → /zr2 game start <当前世界>
/zr shop               → /zr2 menu shop
/zr quest              → /zr2 task list
/zr randomgun          → /zr2 weapon random
/zr select <id>        → /zr2 weapon select <id>
/zr unselect           → /zr2 weapon unselect
/zr transfer <玩家> <金额> → /zr2 coins transfer ...
/zr migrate            → /zr2 v1 migrate
```

## PlaceholderAPI 占位符

| 占位符 | 值 |
|---|---|
| `%zombierun_human_count%` | 人类数量 |
| `%zombierun_zombie_count%` | 僵尸数量 |
| `%zombierun_alpha_zombie_name%` | 母体名称 |
| `%zombierun_alpha_zombie_health%` | 母体血量 |
| `%zombierun_alpha_zombie_max_health%` | 母体最大血量 |
| `%zombierun_alpha_zombie_health_percent%` | 母体血量百分比 |
| `%zombierun_game_state%` | 游戏状态 |
| `%zombierun_time_left%` | 剩余时间（秒） |
| `%zombierun_progress%` | MapFlow 进度 |
| `%zombierun_level%` | 当前等级 |
| `%zombierun_xp%` | 当前经验 |
| `%zombierun_title%` | 装备的称号 |
| `%zombierun_total_kills%` | 总击杀数 |
| `%zombierun_coins%` | 硬币数 |
| `%zombierun_stamina%` | 当前体力 |
| `%zombierun_stamina_bar%` | 体力条 |
| `%zombierun_room%` | 当前房间号 |
| `%zombierun_team%` | 当前队伍 |
