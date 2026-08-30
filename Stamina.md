# 体力系统

v2 体力系统只对 **RUNNING 状态的人类** 生效，等待者、观战者、僵尸不消耗体力。

## 基础数值

可在 `plugins/zombie-run-v2/config/settings.yml` 的 `stamina` 节配置：

| 属性 | 默认值 |
|---|---|
| 最大体力 | 20.0 |
| 疾跑消耗 | 0.25 / 5 tick |
| 静止恢复 | 0.08 / 5 tick |
| 疲劳恢复延迟 | 40 tick |
| 恢复门槛 | 4.0 |

## 疲劳机制

当体力耗尽：

1. 无法疾跑
2. 获得 **缓慢 II + 虚弱 I + 发光** 药水效果
3. ActionBar 显示当前体力百分比

## ActionBar

人类玩家在 RUNNING 状态会看到体力提示：

```
体力 85%
```

## PlaceholderAPI

| 占位符 | 值 |
|---|---|
| `%zombierun_stamina%` | 当前体力百分比（0~1） |
| `%zombierun_max_stamina%` | 最大体力 |
| `%zombierun_stamina_bar%` | 体力条字符串 |
| `%zombierun_stamina_state%` | 当前状态（normal / exhausted / recovering） |
