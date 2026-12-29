# 《魔法门之黑暗弥赛亚》Steam 简体中文补丁与 Win11 / 4K 兼容修复

> ## 🙏 致谢与出处声明（必读）
>
> - 本仓库**绝大部分汉化与校对功劳均归属于原简体中文汉化作者与整理者**。
> - 本人仅在游玩 **Steam 版** 时针对 **Windows 11 + 4K 分辨率** 做了一些兼容性修修补补（SteamPipe VPK 无损适配、4K 折行防卡死与部分文本/标签纠错）。
> - 原简体中文版本下载出处：**[迎接2024，《暗黑弥赛亚》完全中文版 - 百度贴吧](https://tieba.baidu.com/p/8812814156)**
> - 本仓库仅供学习研究与老游戏交流使用，**不包含游戏本体程序（`mm.exe` 等），也不包含约 668 MB 的汉化过场动画（`.bik`）**。
>   - 如需带中文字幕的 10 个过场动画，请前往上述贴吧原帖下载完整版，并将其 `mm\media\*.bik` 文件覆盖到 Steam 游戏目录的 `mm\media\` 下即可。

---

## ⚠️ 重要提示与已知问题

- 本人已使用本补丁在 **Windows 11 + 4K（3840×2160）分辨率** 下完整通关。
- **已知问题**：尽管已大幅解决打开物品栏、查看装备、翻阅书籍和按 `O` 打开任务目标时的稳定卡死，但受限于这款 2006 年早期 Source 引擎老游戏自身的兼容性，**游玩过程中仍会偶尔遭遇不明原因的程序卡死**（已遇过数次，未继续逐一排查修复，但不影响勤存档正常通关）。
- 强烈建议配合下文的 **无边框窗口化**、**任务管理器“置于顶层”** 以及 **勤按快速存档（F5）** 游玩。

---

## 🛠️ 本次修补与 4K 适配内容

### 1. SteamPipe VPK 无损适配
- 保留 Steam 原版主程序 `mm.exe`、`bin\` 与 `vpks\`，仅以散装资源方式覆盖 `mm\resource\` 与 `mm\scripts\`（Source 引擎散装文件优先级高于 VPK）。
- 保留 4GB 补丁（Large Address Aware）兼容，不破坏 Steam 启动校验。

### 2. 文本、编码与标签纠错
- **修复 224 处 `U+E6A3`（``）乱码换行符**：将成对乱码还原为标准字面量 `\n`（`mm_itemnames_schinese.txt` 修复 88 处，10 个关卡 `system_strings_lvl_*.txt` 修复 136 处）。
- **修复 `mm_itemnames_schinese.txt` 第 2948 行缺失左引号**：`"GameUI_BenchmarkResults_UploadNow" "丢传结果到"`。
- **补全空白武器说明**：补回 `dagger_holy_name`（“龙牙匕首”）与 `dagger_holy_description` 简体说明。
- **修复“盗贼大师套装”漏译**：将第 608 行错拼的双下划线键名 `player_armor_thief__ADV_desc` 修正为 `player_armor_thief_ADV_desc`（使其正常显示中文说明而非回退英文）。
- **修复第 3 章《龙族锻造技术大全》标签未闭合**：将 `system_strings_lvl_03.txt` 中 `bk03_forge` 混入的全角 `＠`（`U+FF20`）修正为半角 `@`（使 `@B...@` 粗体标签从奇数 19 恢复为偶数 20 闭合）。
- **规范第 7 章跨多行书籍**：将 `system_strings_lvl_07.txt` 原第 92～117 行跨 26 行的 `book_garan_content`（《探险队日志》）合并为规范单行 KeyValues 并做智能折行。
- **修正笔误**：修正 `garlic_description` 中的 `。，` 为 `，`；修正 `l10_objective_activate_portal` 中的 `阿阿南迪尔` 为 `阿南迪尔`。
- 所有修改后的文本文件均严格保持 **`UTF-16 LE with BOM`（`FF FE`）** 编码与单行 KeyValues 结构。

### 3. 4K 防卡死与排版适配
**问题根因**：
1. 2006 年版 Source 引擎的 VGUI 文本框**不会在连续汉字之间自动折行**，且最高只预设到 `1600×1200`（`yres "1200 10000"`），在 4K 分辨率下原简体版暴涨的字号配上无换行的中文长句会直接撑爆文本框，触发无限折行死循环（CPU 占满卡死）。
2. 道具悬浮框启用了“两端对齐”，若仅靠插入空格断行会导致行内空格被异常拉宽；改用硬换行 `\n` 可避免拉伸。

**调整措施**：
- **调整 `mm/resource/clientscheme_schinese.res` 4K 档位（`yres "1200 10000"`）安全字号**：

  | 字体块 | 原简体版 | 繁体保守版 | 本补丁 4K 调整 |
  | :--- | :---: | :---: | :---: |
  | `ActivePanelName` | 43 | 20 | **28** |
  | `Item_Description` | 43 | 20 | **26** |
  | `Fly_over_Title` | 34 | 20 | **26** |
  | `Fly_over_level_Title` | 34 | 20 | **26** |
  | `Fly_over_level_description` | 34 (`antialias 1`) | 15 (`antialias 0`) | **24 (`antialias 1`)** |
  | `HudHintTextLarge` | 44 | 18 | **28** |
  | `HudHintTextSmall` | 44 | 18 | **26** |
  | `Objectives_title` | 44 | 44 | **30** |
  | `Objectives_description` | 44 | 44 | **26** |

- **全量智能 `\n` 折行（无多余空格、保护 `$变量$` / `%按键%` / `@标签@`、统一全角中文括号 `（）`）**：
  - 装备 / 道具 / 技能树说明：每行 **≤ 14.5 全角字宽**
  - 全部书籍 / 纸条 / 告示正文（含 `book_1_text`～`book_8_text`、`*_text`、`*_content`、`bk*`）：每行 **≤ 20 全角字宽**
  - 全部关卡任务目标（`obj` / `Objective`）：每行 **≤ 15 全角字宽**
  - 其他超长关卡提示：每行 **≤ 24 全角字宽**

---

## 📦 Steam 版安装方法

1. **备份原文件**：建议先备份游戏目录 `mm\` 下可能被覆盖的文件。
2. **设置 Steam 语言**：确保 Steam 客户端语言为 **简体中文**（游戏会自动读取 `*_schinese` 资源）。
3. **覆盖补丁**：下载本仓库后，将 `patch\mm` 文件夹直接复制到 Steam 游戏根目录合并覆盖：
   ```text
   ...\steamapps\common\Dark Messiah Might and Magic Single Player\
   ```
4. **（可选）汉化过场动画**：如需 10 个带中文字幕的过场动画，请从 [贴吧原帖](https://tieba.baidu.com/p/8812814156) 获取以下 `.bik` 文件覆盖到 `mm\media\`：
   `Intro.bik`、`altar_leanna.bik`、`altar_xana.bik`、`cutscene_boat_nightmare.bik`、`cutscene_dinner.bik`、`cutscene_phenrig_briefing.bik`、`cutscene_phenrig_briefing_demonic.bik`、`death.bik`、`zig_leanna.bik`、`zig_xana.bik`。
   > 提示：如果在 Steam 启动项中加了 `-novid`，会跳过开场动画 `Intro.bik`，但**不影响**游戏内剧情过场动画。以后若在 Steam 中“验证游戏文件完整性”，`mm\media\*.bik` 会被还原成英文原版，重新覆盖一次即可。

---

## 🖥️ Win11 + 4K 实测推荐配置（防启动失败与闪退）

1. **打 4GB 补丁（必做）**
   - 备份 Steam 根目录的 `mm.exe`，使用 [NTCore 4GB Patch](https://ntcore.com/?page_id=371) 为 `mm.exe` 开启 `Large Address Aware`，减少读图/战斗内存溢出闪退。
2. **Steam 启动选项**（右键游戏 → 属性 → 通用 → 启动选项，分辨率按屏幕实际修改）：
   ```text
   -windowed -noborder -w 3840 -h 2160 +datacachesize "128" +fps_max 60 +map_background none +mat_forcemanagedtextureintohardware 0
   ```
   - 如想跳过开场动画，可额外加上 `-novid`。
3. **`mm.exe` 兼容性设置**
   - 右键 `mm.exe` → 属性 → 兼容性：勾选 **禁用全屏优化**、**以管理员身份运行此程序**（若仍无法启动，可再勾选 **Windows XP (Service Pack 3)** 兼容模式）。
4. **游戏内与覆盖软件**
   - 视频设置中**关闭 HDR**，贴图/模型细节设为 **中或高**；关闭 Steam 游戏内覆盖及 MSI Afterburner / RivaTuner 等第三方帧数监控软件。
5. **常见问题急救**
   - **防止卡死只能注销电脑**：按 `Ctrl + Shift + Esc` 打开任务管理器 → 设置 → 勾选 **置于顶层**。
   - **退出游戏后系统变卡**：先在任务管理器“详细信息”中检查并结束残留的 `mm.exe`；若无残留，按 **`Win + Ctrl + Shift + B`** 重启显卡驱动即可瞬间恢复流畅。
   - **退出后多出法语输入法**：育碧/Arkane 原版祖传 Bug，按 `Win + 空格` 切回即可，重启电脑会自动消失。
   - **配置改坏无法进游戏**：打开注册表编辑器删除 `HKEY_CURRENT_USER\Software\Valve\Source\mm\Settings`。

---

## 📁 目录结构

```text
.
├── README.md
└── patch/
    └── mm/
        ├── resource/
        │   ├── clientscheme_schinese.res       # 调整后的 4K 安全字号配置
        │   ├── sourcescheme_schinese.res       # 简体界面方案
        │   ├── mm_itemnames_schinese.txt       # 修复并智能折行后的全量物品/技能/书籍文本
        │   ├── *.ttf                           # 17 个简体中文字体
        │   └── schinese/                       # 27 个关卡对话字幕与系统提示（已修复并折行）
        └── scripts/
            ├── mm_hud_resolutions_schinese.txt
            ├── hud_800x600_schinese/
            ├── hud_1024x720_schinese/
            ├── hud_1280x960_schinese/
            └── hud_1600x1200_schinese/
```
