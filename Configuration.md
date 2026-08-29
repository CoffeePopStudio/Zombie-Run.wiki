# 配置指南

当前为 **v2** 配置。数据目录：`plugins/zombie-run-v2/`

## 推荐方式：用命令配置

v2 的大部分地图内容（arena / 门 / 按钮 / 重生点 / MapFlow）都可以用命令生成，不需要手写 YAML：

```bash
/zr2 postool
/zr2 door add normal
/zr2 button add ... normal 1
/zr2 respawn add ... WAIT ...
```

命令会自动创建 arena、自动推断 `axis` / `front`。

## 配置文件结构

```text
plugins/zombie-run-v2/
├── config/
│   ├── settings.yml        # 游戏/体力/经济/平衡/开局效果
│   ├── arenas/*.yml        # 每张地图的门/按钮/重生点/MapFlow
│   ├── tasks.yml           # 每日/每周任务（可留空使用内置任务池）
│   └── weapons.yml         # 武器配置
└── data/
    ├── zr_economy.db       # 玩家经济/进度
    └── zr_tasks.db         # 任务进度
```

## settings.yml 主要项

```yaml
schema: 2
debug: false

game:
  default-world: world
  start-delay: 30
  min-players: 8
  max-players: 0          # 0 = 不限制
  max-duration: 1800

stamina:
  max: 20.0
  sprint-drain: 0.25
  regen: 0.08
  exhaust-delay-ticks: 40

start-effects: []          # 开局执行的控制台命令，可用 {world}

balance:
  door-open-cooldown-ms: 0
  transfer-countdown-sec: 10
  helicopter-countdown-sec: 30
  infect-countdown-sec: 3
  respawn-delay-ticks: 100
  ads-speed-multiplier: 1.0
  default-move-speed: 0.2

economy:
  kill-zombie-coins: 50
  kill-zombie-xp: 30
  kill-zombie-main-coins: 150
  kill-zombie-main-xp: 30
  infect-human-coins: 50
  infect-human-xp: 20
  headshot-xp: 5
  pass-door-xp: 5
  survive-human-coins: 200
  human-win-xp: 100
  participate-xp: 50
  rank-reward-coins: [200, 150, 100]
```

## arena 文件

每张地图一个文件：`config/arenas/<名称>.yml`

```yaml
schema: 2
name: mymap
world: world

doors: { }
buttons: { }
respawns: { }
map-flow: { }
```

一般不需要手动编辑，用命令即可：

```bash
/zr2 door add normal
/zr2 button add <x> <y> <z> normal 1
/zr2 respawn add WAIT <x> <y> <z>
```

## MapFlow

MapFlow 定义完整地图流程：自动开局 → 门推进 → 终点/撤离/感染结算。

```bash
/zr2 mapflow init <arena>
/zr2 mapflow set <arena> min-players 2
/zr2 mapflow set <arena> max-duration-seconds 600
/zr2 mapflow finish <arena> door 3
```

## v1 迁移

如果已有 v1 配置/数据：

```bash
/zr2 v1 migrate
/zr2 v1 migrate-data [--overwrite]
```

会迁移门/按钮/重生点/快照，以及玩家硬币/等级/经验/称号/击杀/感染/场次/胜场等数据。
