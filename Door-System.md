# 门系统

门是 ZombieRun 的核心机制。玩家按顺序通过大门向终点推进。

## 门是什么：一面墙/一个平面

在 v2 里，门被理解为一个**平面（墙）**，由两个参数描述：

- `axis`：你穿过这面墙时，坐标变化的方向（墙的法线方向）
  - `x`：从东/西方向穿墙
  - `z`：从南/北方向穿墙
  - `y`：从上方/下方穿墙（地板/天花板门）
- `front`：这面墙的**终点侧**
  - 玩家从起点侧穿到终点侧 = 算通过
  - 从终点侧走回起点侧 = 不算通过

## 懒人建门（推荐）

```bash
# 1. 拿选区棒
/zr2 postool

# 2. 左键选墙面一个角，右键选墙面另一个角

# 3. 站在“玩家等门的那一侧”（起点侧）

# 4. 建门
/zr2 door add normal
```

插件会自动：

- 当前世界没有 arena 时自动创建 arena
- 根据选区自动判断 `axis`
- 根据你站在起点侧，自动把 `front` 设为另一侧（终点侧）

## 门模式

| 模式 | 触发方式 | 门号 | 用途 |
|---|---|---|---|
| `normal` | 人类右键按钮 | 自动递增 | 游戏主流程门 |
| `player` | 开局自动开启 | 无 | 人类初始区域的出口 |
| `zombie` | 开局延迟开启 | 无 | 僵尸初始区域的出口 |
| `start` | 游戏开始即开启 | 无 | 起始门 |

```bash
/zr2 door add normal
/zr2 door add player
/zr2 door add zombie
/zr2 door add start
```

v1 兼容写法：

```bash
/zr doors add normal
/zr doors add player
/zr doors add zombie
/zr doors add start
```

## 手动指定 axis / front

如果你不想让插件自动判断，也可以手写：

```bash
/zr2 door add --arena mymap 10 64 100 10 64 120 x positive
```

`axis`：`x` / `z` / `y`
`front`：`positive` / `negative`

## 门生命周期

```
按钮触发
  ↓
开门倒计时
  ↓
门开了（方块变空气）
  ↓
关门倒计时
  ↓
关门判定（一次性，方块恢复）
  ├── 已通过玩家 → 更新房间号 + 触发特殊行为（如有）
  └── 未通过玩家 → 传送倒计时 → 传送到 DOOR_PLAYER / DOOR_ZOMBIE 重生点
```

## 门组

多扇门使用相同 `group` 名即为一个**门组**。同组门共享门号、联动开启/关闭。

```bash
/zr2 door add normal --group subway_line1
/zr2 door add normal --group subway_line1
```

## 门管理命令

```bash
/zr2 door list [世界]
/zr2 door info <id>
/zr2 door test <id>
/zr2 door trigger <门号>
/zr2 door remove <id>
/zr2 door edit <id> [--open N] [--close N] [--group G] [--mode MODE] [--number N]
/zr2 door reset
```

## 按钮

按钮方块必须是 `REDSTONE_LAMP` 或 `LEVER`。

### 普通按钮

```bash
/zr2 button add [--arena <名称>] <x> <y> <z> normal <门号...>
```

人类右键触发开门倒计时。触发成功后按钮会点亮为 `SEA_LANTERN`，一段时间后还原。

### 撤离按钮（直升机）

```bash
/zr2 button add [--arena <名称>] <x> <y> <z> escape
```

人类右键启动直升机撤离倒计时，倒计时结束人类获胜。

## 重生点

```bash
/zr2 respawn add [--arena <名称>] <type> <x> <y> <z> [door-number] [yaw] [pitch]
/zr2 respawn remove <id>
/zr2 respawn list [世界]
```

`type`：`WAIT` / `PLAYER` / `ZOMBIE` / `ZOMBIE_MAIN` / `DOOR_PLAYER` / `DOOR_ZOMBIE`

## 特殊传送行为

关门时自动传送“已通过”的玩家，支持人类/僵尸独立目标坐标。

```bash
/zr2 door behavior info <id>
/zr2 door behavior set <id> elevator|subway|airport [--human x,y,z] [--zombie x,y,z] [--line name] [--countdown n]
/zr2 door behavior remove <id>
```

- `elevator`：垂直传送，只改 Y
- `subway`：立即传送到绝对坐标
- `airport`：延迟传送，支持 `--delay ticks`（`delay-ticks` 已生效）

## 房间号系统

每个玩家有一个 `room` 属性：

- 关门时通过门判定 → `room` 更新为该门号
- 用于 PlaceholderAPI：`%zombierun_room%`
