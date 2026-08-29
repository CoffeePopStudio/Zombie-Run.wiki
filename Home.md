# ZombieRun 僵尸快跑

ZombieRun 是一个适用于 **Paper / Folia** 的非对称 PvP 小游戏插件。

当前活跃分支为 **v2**：插件名 `zombie-run-v2`，数据目录 `plugins/zombie-run-v2/`。

## 游戏概述

- **人类**：按顺序通过一扇扇大门向终点逃生，可以使用枪械对抗僵尸
- **僵尸**（含 1 名母体）：近战感染人类，将所有人类变为僵尸即可获胜
- **撤离**：人类通过逃生按钮启动直升机，倒计时结束后全员撤离获胜

## 核心特性

| 系统 | 说明 |
|---|---|
| **多阶段门系统** | 支持门组、Y 轴门、平面穿越检测、方块精确恢复 |
| **特殊传送门** | 电梯（垂直传送）、地铁（远距离传送）、机场专线（延迟传送） |
| **体力系统** | 人类疾跑消耗体力，疲劳后无法疾跑并附加惩罚 |
| **枪械系统** | 基于 QualityArmory，支持商店购买、补弹、随机枪、预选武器 |
| **硬币经济** | SQLite 持久化，击杀/感染/逃生获取硬币，支持转账与排行榜 |
| **等级 & XP** | 经验升级系统，解锁称号 |
| **每日/每周任务** | 支持 8 类任务，含固定 + 随机任务池 |
| **称号系统** | 等级解锁称号，GUI 选择/清除 |
| **MapFlow** | 完整地图流程：自动开局 → 门推进 → 终点/撤离/感染结算 |
| **Folia 支持** | 使用 region/entity scheduler 适配 Folia |

## 懒人快速开始

```bash
# 1. 拿选区棒
/zr2 postool

# 2. 选墙面两个角（左键一个角，右键另一个角）

# 3. 站在“玩家等门的那一侧”

# 4. 建门（自动创建 arena、自动推断 axis/front）
/zr2 door add normal      # 普通门
/zr2 door add player      # 人类起始门
/zr2 door add zombie      # 僵尸起始门
/zr2 door add start       # START 门
```

## 命令

- 主命令：`/zr2`
- v1 兼容命令：`/zr`（自动映射到 v2 逻辑）
- 常用：`/zr2 help`、`/zr2 door add`、`/zr2 button add`、`/zr2 respawn add`、`/zr2 game start`、`/zr2 menu shop`

详见 [命令参考](Commands) 与 [门系统](Door-System)。

## 权限

| 权限 | 说明 | 默认 |
|---|---|---|
| `zombie.run.v2.admin` | 管理命令 | OP |
| `zombie.run.v2.player` | 玩家基础命令 | true |

## 依赖

- **必需**：Paper / Folia、[QualityArmory](https://www.spigotmc.org/resources/qualityarmory.31961/)
- **可选**：[PlaceholderAPI](https://www.spigotmc.org/resources/placeholderapi.6245/)、[Multiverse-Core](https://www.spigotmc.org/resources/multiverse-core.390/)

## 安装

1. 下载 `zombie-run-v2.jar` 放入 `plugins/`
2. 重启服务器，自动生成 `plugins/zombie-run-v2/` 配置
3. 用 `/zr2 postool` + `/zr2 door add` 开始建图
4. `/zr2 reload` 热重载

## 页面导航

- [配置指南](Configuration)
- [命令参考](Commands)
- [门系统](Door-System)
- [武器系统](Weapons)
- [进度系统](Progression)
- [体力系统](Stamina)
