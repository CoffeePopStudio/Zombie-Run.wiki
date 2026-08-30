# 武器系统

人类使用枪械对抗僵尸。v2 基于 **QualityArmory** 实现武器，配置在 `plugins/zombie-run-v2/config/weapons.yml`。

## 操作方式

| 操作 | 行为 |
|---|---|
| **左键** | 射击 |
| **右键** | 开镜 ADS（视 QualityArmory 设置） |
| **F 键** | 换弹/快捷商店（潜行+F 打开商店） |
| **切枪** | 取消换弹/停止连射 |

## 武器命令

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

- `weapon random` 会补 1 个弹匣
- `weapon give` 会补 1 个弹匣
- `weapon select` 预选武器后，开局自动扣款购买并发放

v1 兼容：

```bash
/zr randomgun        # 随机武器
/zr select <id>      # 预选武器
/zr unselect         # 取消预选
```

## 商店

```bash
/zr2 menu shop
```

- 点击武器立即购买并发放，发枪失败会退款
- 可购买补弹
- 预选武器请使用 `/zr2 weapon select <id>`

## 配置示例

`plugins/zombie-run-v2/config/weapons.yml`

```yaml
weapons:
  ak47:
    id: ak47
    display-name: AK-47
    type: AK-47
    category: GUN
    price: 500.0
    enabled: true
```

字段说明：

| 字段 | 说明 |
|---|---|
| `id` | 插件内唯一 ID |
| `display-name` | 显示名称 |
| `type` | QualityArmory 枪械类型名 |
| `category` | `GUN` / `MELEE` / `SPECIAL` |
| `price` | 商店价格（硬币） |
| `enabled` | 是否启用/可购买 |

## 默认武器

默认配置包含：

- AK-47
- M4A1
- 战术小刀
