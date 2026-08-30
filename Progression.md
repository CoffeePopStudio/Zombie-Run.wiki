# 进度系统

ZombieRun v2 包含等级、称号、每日/每周任务进度，数据通过 SQLite 持久化。

## 等级与经验

当前 v2 升级公式：

```
所需 XP = 100 × 当前等级
```

| 等级 | 升级所需 XP |
|---|---|
| 1 | 100 |
| 2 | 200 |
| 5 | 500 |
| 10 | 1000 |
| 20 | 2000 |

### 获取途径

| 行为 | XP |
|---|---|
| 击杀僵尸 | 可配置（默认 30） |
| 击杀母体 | 可配置（默认 30） |
| 感染人类 | 可配置（默认 20） |
| 爆头 | 可配置（默认 5） |
| 通过一扇门 | 可配置（默认 5） |
| 人类胜利 | `human-win-xp`（默认 100） |
| 参与对局 | `participate-xp`（默认 50） |
| 任务奖励 | 每个任务单独配置 |

## 称号系统

当前 v2 称号列表（等级解锁）：

| 等级 | 称号 |
|---|---|
| 1 | 新人 |
| 5 | 跑酷者 |
| 10 | 门之守护者 |
| 15 | 僵尸杀手 |
| 20 | 逃生专家 |
| 30 | 金色传说 |

```bash
/zr2 menu titles          # 打开称号选择 GUI
/zr2 title set <玩家> <称号>
/zr2 title clear <玩家>
```

## 任务系统

支持 8 类任务：

| 类型 | 说明 |
|---|---|
| `DOOR_PASSES` | 通过门 |
| `ZOMBIE_KILLS` | 击杀僵尸 |
| `KILL_ALPHA` | 击杀母体 |
| `INFECT_HUMAN` | 感染人类 |
| `PLAY_GAME` | 参与对局 |
| `HUMAN_WIN` | 人类胜利 |
| `SURVIVE_TIME` | 存活时间（秒） |
| `DEAL_DAMAGE` | 造成伤害 |

- 每日任务按自然日重置
- 每周任务按 ISO 周重置
- 未配置 `tasks.yml` 时也会启用内置固定 + 随机任务池

```bash
/zr2 task list
/zr2 task claim <任务id>
/zr2 menu tasks
```

## 查看进度

```bash
/zr2 profile [玩家]
/zr2 menu profile
```

档案显示：

- 等级、经验、硬币、称号
- 门数、击杀、感染
- 场次、人类胜利
- 已解锁称号数量

## 管理命令

```bash
/zr2 xp add <玩家> <数量>
/zr2 xp set <玩家> <数量>
/zr2 level set <玩家> <等级>
/zr2 reset <玩家>
/zr2 coins add|give|remove|set|get|spend|transfer|top
```

## 数据存储

- `plugins/zombie-run-v2/data/zr_economy.db`
  - 表：`player_data_v2`（硬币/经验/等级/称号/击杀/门数/感染/场次/胜场/解锁称号）
- `plugins/zombie-run-v2/data/zr_tasks.db`
  - 表：`player_tasks_v2`（任务进度）
