# FTB Quests: Vanilla Exploration & Fungal Infection: Spore (1.21.1 NeoForge)

一套为 **Minecraft 1.21.1 (NeoForge)** 制作的干净、无奖励、零缺失物品的 **FTB Quests** 自定义任务章节，包含 **中英文双语翻译**（`zh_cn.snbt` / `en_us.snbt`）。

Clean, reward-free FTB Quests chapters for **Minecraft 1.21.1 (NeoForge)** covering modern vanilla exploration (1.19–1.21) and **Fungal Infection: Spore**, with both Chinese (`zh_cn.snbt`) and English (`en_us.snbt`) translations.

## 包含章节 / Included Chapters

| 文件 / File | 章节名 / Title | 任务数 / Quests | 内容简介 / Overview |
| --- | --- | :---: | --- |
| `chapters/vanilla_exploration.snbt` | 原版新纪元探索 / Vanilla Modern Exploration | 34 | 1.19 深暗之域与远古城市（幽匿、回响碎片、追溯指针、唱片 5、监守者）、1.20 考古与嗅探兽、1.21 试炼密室与不祥事件（旋风人、不祥试炼钥匙、沉重核心、重锤、风弹）、下界合金升级与盔甲纹饰模板 |
| `chapters/spore.snbt` | 真菌感染：孢子 / Fungal Infection: Spore | 47 | 初遇菌染体、基础与高阶材料（附 Wiki 掉落来源）、防护装备、**11 个核心机器与工具的详细机制说明**（扫描器、手术台、孵化器、异常检测仪、全球感应脉冲机 T.G.P、急冻分配单元 CDU、手持式低温注射器 PCI、生物链锯剑 Reaver、防毒面具、注射器/注射枪）、菌染武器/护甲/菌翼与终局 Boss |
| `chapters/spore_bestiary.snbt` | 菌染生物图鉴 / Spore Bestiary | 78 | 按官方分类（基础菌染体 / 进化体 / 超进化体 / 实验体 / 异常体 / 器官体 / 灾厄巨兽 / 神性母皇）排成 8 行的击杀图鉴，每项含刷怪蛋图标、威胁度、生命值、护甲值、攻击力与实体 ID |

## 测试环境 / Tested With
- **Minecraft**: `1.21.1` (NeoForge)
- **FTB Quests**: `2101.1.42`
- **Fungal Infection: Spore**: `2.2.1c`
- 所有任务 ID 均为合法的正 64 位十六进制 ID（首位 `0–7`），不会被 FTB Quests 加载时重新随机。

## 安装方法 / Installation
1. 将 `config/ftbquests/quests/chapters/` 下的 `.snbt` 文件复制到你的整合包目录 `config/ftbquests/quests/chapters/` 中。
2. 翻译文件：
   - 如果你的整合包还没有 `lang/zh_cn.snbt` / `lang/en_us.snbt`，直接复制过去即可；
   - 如果**已有**语言文件，请把本仓库 `lang/zh_cn.snbt`（和 `en_us.snbt`）大括号 `{ ... }` 内部的条目**合并**进你现有的文件中（不要直接覆盖）。
3. 进游戏执行 `/ftbquests reload` 或重启游戏即可生效。

## 小提示 / Tips
- 本仓库所有任务默认**无奖励**，方便直接整合进任意生存/硬核整合包。
- 在 NeoForge 1.21.1 下如需在任务书中悬停物品按 `R` / `U` 跳转 **JEI**，请记得同时安装 **`FTB XMod Compat`**。
- **Spore** 生物数值、机器机制与掉落来源整理自官方 Wiki（[fungalinfectionspore.wiki](https://www.fungalinfectionspore.wiki/)）以及 `spore_1.21.1_2.2.1c_neo.jar` 实测数据。

## 数据来源与致谢 / Credits
- Generated & validated with assistance from **Antigravity** (AI coding assistant by Google DeepMind)
- Fungal Infection: Spore Wiki: https://www.fungalinfectionspore.wiki/
- FTB Quests: https://github.com/FTBTeam/FTB-Quests
